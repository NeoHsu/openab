# ADR: Teams Public-Preview Message Reactions

- **Status:** Accepted for opt-in testing; automated implementation and Personal
  baseline, including soft- and hard-stall mappings, are live-verified
- **Date:** 2026-08-09
- **Author:** Neo Hsu
- **Scope:** Microsoft Teams bot-only reaction preview
- **Related:**
  - [Teams ADR index](README.md#teams-bot-only-decisions)
  - [Teams live-validation tracker](../msteams-live-validation.md)
  - [Gateway capability and delivery semantics](gateway-capabilities-and-delivery-semantics.md)
  - [Teams ephemeral ingress state](teams-ephemeral-ingress-state.md)
  - [Teams bot-owned message mutations](teams-owned-message-mutations.md)

---

## Context

Microsoft's Teams SDK exposes public-preview add/remove reaction operations on
the Bot Connector conversation API. They use the authenticated Bot Framework
`serviceUrl`, conversation ID, activity ID, and bot token already required for
normal sends. They do not require Microsoft Graph, RSC, a delegated user token,
or a new manifest permission.

OpenAB previously treated `add_reaction` and `remove_reaction` as successful
no-ops for Teams. Enabling the preview by default would change existing
behavior, create new status side effects, and rely on a tenant feature that is
not yet generally available.

## Decision

### Explicit opt-in

Add this first-class setting:

```toml
[teams]
reactions_enabled = false
```

The environment fallback is `TEAMS_REACTIONS_ENABLED`. Only `true` or `1`
enables the preview. Missing, false, zero, empty, or invalid values remain
fail-closed at `false`.

When disabled:

- reaction commands preserve the legacy successful no-op;
- no route lookup, token request, or Connector write occurs;
- Teams advertises `status_backend = none` to a negotiated Core.

When enabled, Standalone and Unified advertise `supports_reactions = true`.
They select `status_backend = reactions` unless Core explicitly selects the PR 6
processing-message backend. In that combined mode, reactions provide only the
permanent queued receipts while the turn-local message provides transient
progress. Streaming remains disabled and reaction support does not enable any
other Teams capability.

### Bot Connector operations

OpenAB uses the existing Bot Framework token and validated public-cloud
`serviceUrl`:

```text
PUT    {serviceUrl}/v3/conversations/{conversationId}/activities/{activityId}/reactions/{reactionType}
DELETE {serviceUrl}/v3/conversations/{conversationId}/activities/{activityId}/reactions/{reactionType}
```

All path values are appended as URL path segments. Empty reaction writes send
`Content-Length: 0`; live commercial Connector traffic returned `411 Length
Required` when the PUT had neither content length nor chunked framing. The
existing same-origin redirect policy, timeout, bounded error body, token
redaction, and commercial public-cloud endpoint policy apply unchanged.

Reaction writes share the idempotent PUT/DELETE outcome classifier. HTTP
success is `Delivered`; explicit 3xx/4xx is `Rejected`; timeout, disconnect, or
5xx is `Unknown`. An explicit `429` with `Retry-After` no greater than one
second receives at most one internal retry. A bounded retry emits a warning
containing only the static operation name and `retry_after_ms`; it does not log
the Connector URL, conversation, activity ID, or token. There is no
POST/fresh-send fallback.

### Scope and target trust

A reaction target may be:

- an authenticated inbound activity retained in the process-local route index;
- the authenticated reply-chain root of the command's origin route; or
- a confirmed bot-owned activity in the process-local ownership index.

New-field commands require a live origin event route and cannot cross app,
tenant, or conversation scope. Legacy commands without a separate origin are
accepted only when app, conversation, and activity resolve to one unique route;
cross-tenant ambiguity fails closed.

Reaction writes use the same fixed tenant/conversation write shards as sends,
edits, and deletes, with route state revalidated after lock acquisition.

### Reaction IDs

Core emits Unicode status emoji, while the Connector preview expects Teams
reaction IDs. OpenAB maps all default status and completion emoji to IDs from
the Microsoft Teams reactions reference. The generic controller's hard-coded
soft- and hard-stall states are included: `🥱` maps to
`1f971_yawningface`, while `😨` maps to the distinct `fearful` ID so a later
`😱` / `screamingfear` error swap cannot add and remove the same reaction. A
configured value may also be an ASCII reaction ID containing only letters,
digits, `_`, or `-`, up to 128 bytes. Unknown Unicode and unsafe identifiers
are rejected before HTTP.

### Deliberate exclusions

This preview slice does not:

- process inbound `messageReaction` activities;
- add Graph or RSC permissions;
- add reaction-specific required ACK negotiation;
- promise availability outside Microsoft commercial public cloud;
- make native reactions part of the default PR 6 processing-indicator contract;
- persist route evidence across restart or replicas.

## Live-tenant test gate

Enable the setting, restart both peers, and verify personal, group-chat, and
channel-mention turns. The inbound user message should receive status reactions
and Gateway logs should include `gateway → teams reaction`.

Verified on 2026-08-07 in a commercial-cloud Personal chat:

- the tested tenant exposed the public-preview Connector reaction operations;
- add and remove against an authenticated inbound activity both returned
  `Delivered` and were visible in the Teams client;
- the normal status lifecycle retained the queued `👀` receipt, removed the
  temporary `🤔`, and completed with `🆗` plus a mood reaction;
- the `❌` error mapping returned `Delivered`, was visible, and was removed
  without residue;
- a reaction against a bot-owned activity after its delivered delete failed
  closed as `Rejected / reaction_target_not_known`, without entering Connector
  reaction transport;
- after an actual Gateway process restart, a reaction carrying the old origin
  and inbound activity failed closed as `Rejected / target_origin_not_found`
  and did not reappear in the client;
- with a temporary five-second route TTL, add/remove succeeded before expiry and
  a later add failed closed as `Rejected / target_origin_not_found`; the
  original deployment configuration was restored byte-for-byte afterward;
- the probes remained the only WebSocket consumer and produced no `Unknown`
  outcomes.

A separately capped three-write burst returned three `Delivered` outcomes and
emitted no bounded-retry warning, so the tested tenant did not return `429` in
that run. Cleanup removed all test reactions. This is `NOT OBSERVED`, not a
`429 Retry-After` pass; the probe was not escalated beyond three writes.

`NEW EVIDENCE` from a 2026-08-09 Personal ACK-loss probe exercised both stall
timers. The deployed pre-fix Gateway returned four
`Rejected / unsupported_reaction` outcomes: soft-stall `🥱` add, hard-stall
`😨` add plus old `🥱` remove, and old `😨` remove during the final error
swap. The final UI showed `👀` plus the successfully added `😱`; content
ambiguity handling remained independent.

A follow-up Personal turn closed this mapping defect on 2026-08-09. Only
Gateway was replaced with the clean `620f323` image; Core and Tunnel remained
unchanged. Relative to the permanent queued add, Gateway recorded thinking at
+6.507 seconds, soft-stall add at +15.852 and prior-state remove at +16.348,
hard-stall add at +35.809 and soft-stall remove at +36.325, then done add at
+42.494, hard-stall remove at +43.002, and mood add at +43.489. The six adds
and three removes produced no `unsupported_reaction`, other rejection,
`Unknown`, `429`, no-consumer outcome, WebSocket reconnect, or error. The
operator observed both `🥱` and `😨`; the completed UI retained only `👀`,
`🆗`, and the mood reaction. It showed one `Edited` bot activity containing
`[01]` through `[10]` and `PR7-STALL-REACTIONS-OK`, with no duplicate,
warning, or extra placeholder. Core and Gateway remained healthy with one
direct Core WebSocket consumer.

This evidence closes only the tested Personal lifecycle and rejection cases.
The remaining acceptance set must still record:

- add and remove against inbound group-chat and channel activities;
- mappings not exercised by the Personal lifecycle, including tool
  transitions;
- replacement ordering during tool transitions;
- the documented two-reactions-per-second throttle and live
  `429 Retry-After` behavior;
- stale/deleted rejection in the unavailable scopes;
- cross-tenant/cross-conversation rejection;
- behavior when the tenant has not received the public-preview rollout.

Automated mocks prove local routing and transport behavior but cannot close the
Microsoft public-preview availability gate.

## Consequences

### Positive

- Operators can test visible Teams reactions without widening Graph authority.
- Existing deployments remain unchanged until explicit opt-in.
- Reactions cannot be aimed at arbitrary activity IDs or leak `serviceUrl`.
- Default OpenAB status emoji work without operator-specific mapping.

### Negative

- Preview availability and rendering remain tenant-dependent.
- Rapid generic status transitions may encounter the platform's reaction rate
  limit; bounded retries do not guarantee every cosmetic transition is shown.
- Inbound user reactions remain ignored until a separate behavior and trust
  contract is approved.
