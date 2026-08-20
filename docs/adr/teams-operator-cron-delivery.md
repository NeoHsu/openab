# ADR: Teams Operator Cron over Trusted Persistent Conversations

- **Status:** Accepted; review contract frozen
- **Date:** 2026-08-20
- **Author:** Neo Hsu
- **Scope:** Microsoft Teams bot-only Milestone 2 / PR 12
- **Contract revision:** `PR12-RC0`
- **Reviewed head:** `a0e56f805a5b7135726fbf7fbba38d3967257917`
- **Frozen contract SHA-256:** `2ddb1d5e3fe47756e3605636ef19420b87986ca539cfe034820cdf9ec3f30ae7`
- **Frozen by:** owner approval on 2026-08-20
- **Implementation baseline:** `a1bcb1ffac989fd43efe91c5ce9d05b4396e3f4f`
- **Related:**
  - [Teams ADR index](README.md#teams-bot-only-decisions)
  - [Teams live-validation tracker](../msteams-live-validation.md)
  - [Teams trusted persistent conversation registry](teams-trusted-persistent-conversation-registry.md)
  - [Gateway capability and delivery semantics](gateway-capabilities-and-delivery-semantics.md)
  - [Teams real send acknowledgement](teams-real-send-acknowledgement.md)
  - [Basic cron scheduler](basic-cronjob.md)
  - [Review Contract](../review-contract.md)

---

## Context

OpenAB's scheduler can dispatch operator-configured prompts through Discord,
Slack, Telegram, Google Chat, and LINE WORKS adapters. It first posts a visible
cron trigger, then starts or reuses the ACP session only after that trigger send
succeeds. Teams is intentionally absent from `VALID_PLATFORMS` and from the cron
adapter map because ordinary Teams sends require a short-lived inbound event
route.

PR 11 added an explicit-path, default-off Gateway-local registry. A route enters
that registry only after Bot Framework authentication plus Core structural,
typed L2, and L3 admission. The registry retains the complete
app/tenant/Bot-Framework-channel/conversation identity and validated
`serviceUrl`, and exposes only active, non-expired records for PR 12. Core and
ACP never receive the stored reference or `serviceUrl`.

PR 12 connects the existing operator scheduler to that registry without turning
agent-writable usercron into cross-conversation authority. It does not add a new
scheduler, create Teams conversations, install an app, or implement `/remind`.

## Constraints

- Existing deployments and non-Teams cron behavior remain unchanged by default.
- A Teams cron job may target only an exact active, non-expired PR 11 record.
- The complete registry identity must be enforced; conversation ID alone is not
  a registry key.
- `serviceUrl`, the stored record, and app credentials remain Gateway-local and
  never enter Core config, the Gateway wire, ACP input, responses, or logs.
- Config-defined baseline cron is operator authority. The hot-reloaded
  `cronjob.toml` is explicitly agent-writable in current OpenAB documentation and
  is not equivalent authority.
- Standalone and Unified must apply the same lookup, send, delivery-outcome, and
  registry-reconciliation rules.
- Every accepted content POST has a real Bot Framework activity ID. Ambiguous
  writes are `Unknown` and are never retried blindly.
- M0 remains one Gateway writer and one active Standalone Core consumer.

## Current-System Findings

### Scheduler authority and ordering

`[[cron.jobs]]` is immutable process config and is validated at startup. The
scheduler sends the visible cron trigger before it calls `AdapterRouter`, so a
failed destination consumes no ACP session or agent work. The scheduler also
prevents overlap for one job and treats the next matching schedule as a new
execution rather than retrying a failed tick.

The separate `cronjob.toml` overlay is disabled by default but may be
hot-reloaded and written by the agent. It can also execute an operator-approved
local `disable_on_success` command. It therefore cannot safely select an
arbitrary trusted Teams record without a future user/scope binding design.

### Standalone adapter lifetime

At the PR 12 design baseline, Unified mode retained one shared adapter for cron.
Standalone constructed a new `GatewayAdapter` inside each WebSocket connection
loop and did not expose it to the scheduler. PR 12 needs a stable
reconnect-aware proxy: the
proxy delegates to the current negotiated connection, clears it on disconnect,
and never creates a second Gateway WebSocket consumer.

### Microsoft Teams proactive delivery

Microsoft documents scheduled messages as proactive messages. The app must
already be installed in the destination; a stored conversation ID or
conversation reference is required, and the incoming `serviceUrl` should be
retained instead of hardcoding an endpoint. Proactive messaging cannot create a
new group chat or a new Team channel. A blocked or uninstalled app can return
HTTP 403 with `MessageWritesBlocked`; Microsoft also documents
`BotNotInConversationRoster` when the bot is no longer a member of the
conversation.

### Reviewed prior art

OpenClaw revision
[`4994f7bacf308269a0770b4a912c44a746cccec7`](https://github.com/openclaw/openclaw/tree/4994f7bacf308269a0770b4a912c44a746cccec7)
resolves an outbound target through its conversation store, validates the
stored service endpoint/cloud boundary, reconstructs the SDK reference inside
the Teams plugin, and sends directly to the stored conversation. OpenAB adopts
the Gateway-local resolution and endpoint validation, but requires the complete
PR 11 key and active state rather than a conversation-ID-only lookup.

Hermes Agent revision
[`00e5a361b60f621ae2246dffdd0a0252895d8493`](https://github.com/NousResearch/hermes-agent/tree/00e5a361b60f621ae2246dffdd0a0252895d8493)
uses an operator-configured standalone Teams destination and validates its
service host and conversation identifier. OpenAB adopts explicit operator
selection but not a static service URL in Core or config; the trusted registry
remains the only source of the endpoint.

## Decision

### 1. Authority boundary

Only baseline `[[cron.jobs]]` entries may set `platform = "teams"` in PR 12.
These entries are operator-controlled process configuration and intentionally
bypass inbound user L2/L3 checks at execution time, as existing operator cron
does. Their destination is still constrained to a record that previously
passed those checks and remains active.

The usercron loader rejects every Teams entry with a bounded, identifier-free
warning. It does not partially execute the job, resolve a registry record, send
a message, or start ACP. `/remind`, agent-created recurring schedules, and any
user-facing target selector remain separate follow-ups that must bind the
initiating user and scope and revalidate them at execution.

### 2. Additive target configuration

A Teams baseline job keeps `channel` as the stored Teams conversation ID and
adds one required field:

```toml
[[cron.jobs]]
enabled = true
schedule = "0 9 * * 1-5"
platform = "teams"
channel = "<conversation-id>"
teams_tenant_id = "<tenant-id>"
message = "summarize yesterday's merged work"
sender_name = "DailyOps"
timezone = "Asia/Taipei"
```

For Teams jobs:

- `teams_tenant_id` must be present, non-empty, and bounded;
- `thread_id` is rejected because the trusted conversation already encodes the
  Teams Personal, groupChat, or channel route;
- fields used only by agent-writable usercron remain rejected in baseline config;
- a Teams-specific field on any other platform is rejected as a configuration
  error; and
- `bot_framework_channel_id` is the verified Teams transport constant
  `msteams`, while `app_id` comes from the configured Gateway credential. Neither
  is operator-selectable in Core.

Gateway therefore reconstructs and validates the complete registry key:

```text
(configured_app_id, teams_tenant_id, "msteams", channel)
```

The raw `configToml`/`configUrl` chart contract remains authoritative; PR 12 does
not restore removed Helm field rendering or create a second cron configuration
surface.

### 3. Platform-neutral Core route marker

`ChannelRef` gains an optional bounded persistent-conversation target carrying
only tenant ID, Bot Framework channel ID, and conversation ID. It participates
in routing equality so two distinct persistent targets cannot alias, but the
existing session key continues to use the Teams conversation route and does not
serialize the target into ACP sender context.

All existing reactive and non-Teams `ChannelRef` values set the field to
`None`. A Teams cron `ChannelRef` sets it before the visible trigger send; clones
and returned `MessageRef` values preserve it for agent response chunks and
turn-local bot-owned mutations.

### 4. Additive Gateway capability and wire field

`AdapterCapabilities` gains
`supports_persistent_conversation_send`, defaulting to `false`. Gateway
advertises it for Teams only when:

- the PR 11 registry opened safely;
- Teams send ACK is supported; and
- Standalone reports exactly one active Core consumer.

`openab.gateway.reply.v1` gains an optional closed
`persistent_conversation` object containing the non-secret tenant,
Bot-Framework-channel, and conversation identity. It never contains app secret,
OAuth token, `serviceUrl`, message/activity history, or the serialized registry
record. `reply.channel.id` must equal the target conversation ID and proactive
frames have no inbound `reply_to` correlation.

New Core does not emit this field unless the exact capability is available.
Gateway rejects an unnegotiated field, an unsupported topology, malformed or
mismatched identity, or a non-Teams use before lookup or HTTP. The existing PR
11 registration capability is not reused as an optimistic send capability, so
PR 11 Gateway peers fail closed.

### 5. Exact Gateway-local lookup

Gateway combines the wire target with its configured app ID and validates all
fields before acquiring the registry lock. It also reapplies the current
Gateway tenant allowlist. It then obtains a clone only if the exact record is
active and non-expired.

Missing, expired, disabled, revoked, cross-tenant, cross-conversation, wrong
Bot-Framework-channel, unsafe-endpoint, unavailable-registry, and ambiguous
records all return a bounded `Rejected` outcome without OAuth, Connector HTTP,
filesystem mutation, ACP work, or fallback to the ephemeral route cache.
Expired records are not refreshed by cron; only a new trusted inbound activity
can refresh or reactivate them.

### 6. Delivery and turn ordering

For each Teams execution:

1. the scheduler builds the persistent target from operator config;
2. Gateway performs the exact active lookup and conversation write lock;
3. Gateway rechecks active state after locking;
4. the existing outcome-aware Connector path posts one visible cron trigger;
5. only `Delivered` with a non-empty real activity ID allows session/ACP work;
6. agent response sends and ordered chunks repeat the active lookup using the
   preserved target; and
7. turn-local ownership records permit only the activities created by this
   process to be edited, deleted, or reacted to.

Teams is added to the scheduler's threadless platforms. It never calls
`create_thread` or `rename_thread`, and no PR 12 path creates a new Teams
conversation. Personal, groupChat, and channel behavior comes from the trusted
stored conversation itself.

### 7. Registry reconciliation

After a Connector write, Gateway updates the exact registry key without holding
its filesystem mutex across network I/O:

- `Delivered` clears one prior consecutive forbidden-write count;
- an exact HTTP 403 `MessageWritesBlocked` or
  `BotNotInConversationRoster` increments the count and disables the active
  record on the second consecutive result;
- generic 401/403, 404, 413, 429, other 4xx, 5xx, timeout, disconnect, and every
  `Unknown` outcome leave state unchanged; and
- only a later trusted inbound promotion can reactivate a disabled or revoked
  record.

The 403 classifier parses only bounded structured error bodies and emits a
bounded internal reason code; it does not log or persist the response body or
user identity. A registry reconciliation failure is logged count-only and does
not rewrite the already authoritative Connector outcome. No outcome is retried
inside the cron execution.

### 8. Reconnect-aware Standalone proxy

Main creates one stable `ChatAdapter` proxy before spawning the existing
Standalone Gateway connection loop and registers that proxy for Teams cron.
Each connection generation installs its negotiated concrete adapter; disconnect
clears only that generation and wakes pending requests. The proxy never opens a
socket itself.

A call made while disconnected or before the persistent-send capability is
negotiated is rejected before wire output. A call whose frame was accepted but
whose ACK is lost remains `Unknown`. After reconnect, later independent cron
executions use the new adapter and re-resolve the durable record, while an old
connection cannot clear or satisfy requests owned by the new generation.

### 9. Observability and privacy

Teams cron logs may expose platform, schedule/source class, operation class,
outcome class, elapsed time, aggregate registry state counts, and bounded reason
codes. They must not expose the configured prompt, app/tenant/conversation,
Team/channel/activity/sender IDs, target object, full registry path,
`serviceUrl`, credentials, or Connector response body.

The scheduled prompt necessarily enters the selected ACP session, but the
persistent target does not. Tests and live evidence use only synthetic values
or sanitized counts, order, and UI structure.

## Compatibility and Rollout

| Core | Gateway | Behavior |
| --- | --- | --- |
| old | old | Teams cron remains unsupported. |
| old | new | No persistent target is emitted; reactive PR 11 behavior is unchanged. |
| new | old/PR 11 | Capability defaults false; Teams cron stops before wire/ACP. |
| new | new, registry off | Capability false; Teams cron stops before wire/ACP. |
| new | new, registry on | Exact active lookup, required ACK, and reconciliation are enabled. |

Existing non-Teams cron jobs retain their defaults and routing. A recommended
Standalone rollout is Core first with no imminently firing Teams job, verify the
old Gateway fail-closed path, then upgrade Gateway, verify the negotiated
capability, and only then enable a Teams baseline job. Gateway rollback leaves
the PR 11 file untouched; a new Core paired with the rolled-back Gateway simply
cannot fire Teams cron.

## Validation Plan

Automated coverage must include:

1. additive config parsing/defaults plus Teams tenant, field-bound, thread, and
   cross-platform validation;
2. baseline Teams acceptance and unconditional usercron Teams rejection;
3. `VALID_PLATFORMS`, threadless behavior, configured-platform detection, and
   exactly one selected cron adapter in Unified and Standalone modes;
4. stable Standalone proxy behavior before connect, after hello, during ACK,
   after disconnect, and after a new connection generation;
5. additive capability and target wire round trips, missing-field defaults, old
   peers, unsupported topology, and no pre-negotiation send;
6. exact complete-key lookup with current tenant allowlist and no HTTP for
   missing/expired/disabled/revoked/mismatched targets;
7. one real-ID trigger before session/ACP work, no synthetic Teams thread, and
   target preservation through content chunks and turn-local ownership;
8. `Delivered`, `Rejected`, and `Unknown` propagation with no blind retry;
9. exact blocked/not-in-roster parsing, two-result disable, successful reset,
   generic-403/429/5xx/timeout no-state-change, and reconciliation-write failure;
10. same-conversation serialization without cross-conversation head-of-line
    blocking;
11. Unified/Standalone parity and Core-first/new-old rolling combinations;
12. serialization/logging guards proving that persistent records, target IDs,
    response bodies, `serviceUrl`, credentials, and prompts do not leak to ACP,
    responses, or logs; and
13. targeted Core/Gateway/Unified/platform-schema tests, config documentation,
    changed-line formatting, shipping-target Clippy, LSP, links, secret scans,
    and `git diff --check`.

A separately authorized Microsoft 365 acceptance may reuse the existing trusted
Personal record, restart Gateway before the scheduled time, enable one temporary
operator baseline job, and verify:

- no new inbound activity or registration is required;
- exact persistent lookup precedes one trigger content write and all ACP work;
- UI shows one scheduled trigger and one agent response with no duplicate,
  placeholder, or extra activity;
- the registry remains one active record and no identifier or message content is
  retained as evidence;
- Core/Gateway health, restart counts, token equality, direct-consumer count,
  and a post-test quiet soak pass; and
- temporary schedule/config changes are restored byte-exact while accepted
  binaries may remain deployed.

GroupChat/channel UI, destructive uninstall, live blocked-403, TTL-boundary,
and token-rotation cases remain `SKIPPED` unless safe environments and explicit
additional authorization exist.

## Implementation Status

`[IMPLEMENTED AND LIVE VERIFIED — PR12-RC0]` Source commit
`bc2aecc15330af9194f5cce5ca2305d2757606e8` implements bounded Teams baseline
config, unconditional usercron rejection, threadless real-ID trigger gating,
additive persistent target/capability negotiation, exact Gateway-local active
lookup, outcome-aware lifecycle reconciliation, a generation-safe Standalone
adapter proxy, and Unified parity. Persistent writes do not retry; `serviceUrl`
and stored references remain Gateway-local.

### Automated implementation evidence — 2026-08-20

- Core no-default suite: 577 passed, with only the documented macOS
  `secrets::tests::resolve_exec_nonzero_exit` fixture excluded because this host
  has no `/bin/false`.
- Gateway Teams suite: 400 unit tests plus 2 config-first conformance tests
  passed; persistent tests cover exact target rejection, real-ID delivery,
  sanitized `Rejected`/`Unknown`, no retry on persistent `429`, successful
  forbidden-count reset, and two-result disable.
- Root all-features suite: 50 passed, including Unified target mapping,
  registry-gated capability, and exact Standalone/Unified cron-adapter
  selection. All-features test binaries also compile.
- Platform-schema suites: 15 passed, including closed feature/source and Teams
  manifest conformance.
- Core, Gateway Teams, and root all-features Clippy pass with `-D warnings`;
  all-features compile, changed-line formatting, LSP, contract/hash, relative
  links, whitespace, diff-sensitive secret guards, and Helm enabled/disabled
  rendering pass.

### Microsoft 365 Personal live evidence — 2026-08-20

- Clean-context `linux/amd64` Core and Gateway images for the source commit were
  archive-hash verified, removed, reloaded, and checked by image revision and
  binary hash without a registry push. Core-first rollout against the accepted
  PR 11 Gateway fired one bounded synthetic Teams tick, rejected the missing
  persistent-send capability, and produced zero Gateway writes, inbound events,
  agent spawns, or sessions.
- After Gateway rollout, one Gateway-only restart reloaded the unchanged
  generation-20 registry for a second time while Core and Tunnel remained
  unchanged. Both rollout quiet soaks had zero inbound event, content write,
  mutation, reaction, cron fire, or socket error; exactly one direct Standalone
  consumer remained.
- One temporary operator baseline job then used the exact active Personal route.
  It fired once and produced exactly two content writes: the first trigger
  returned the required real platform identifier before one agent spawn and one
  session resume, followed by one agent response write. There were zero inbound
  events, capability rejections, trigger-delivery failures, cron errors, or
  blind retries. Five status-reaction operations and one later bot-owned
  mutation were turn-local operations rather than extra content activities.
- The first harness verdict was a false negative because it treated status
  reactions as forbidden extra activities and its remote Python runtime could
  not parse Docker's nine-digit fractional timestamps. The harness immediately
  restored the temporary config and did not rerun the user-visible schedule.
  Required-ACK control flow, sanitized counts, and the final UI structure jointly
  establish `cron fire → trigger delivered → agent work → response write`.
- Personal UI contained exactly one scheduled trigger and one agent response,
  with zero duplicate, placeholder, or extra content activity. One edit marker
  matched the bot-owned mutation and one status reaction remained visible; the
  response's semantics were not an acceptance criterion. The supplied snapshot
  and displayed text were inspected in place and were not copied or retained.
- Final sanitized inspection found one active generation-20 record with zero
  consecutive forbidden outcomes. Base compose, environment, and config files
  were byte-identical; the temporary job was absent; Core retained no Gateway
  Teams credentials; Core and Gateway were healthy with restart count zero,
  equal non-empty transport tokens, and one direct consumer. A final read-only
  20-second soak had zero inbound event, write, mutation, or reaction.
- Sanitized evidence SHA-256:
  `ec78af676b187bc62d3a16c5a6d1857a6284fe3a91df5e68f2f8e0adc3e0193e`.
  It contains no private Teams identifier, message text, platform write
  identifier, endpoint value, raw log, absolute timestamp, or snapshot copy.
  GroupChat/channel UI, destructive uninstall, live blocked-403, TTL-boundary,
  and token-rotation cases remain `SKIPPED` exactly as scoped.

> **Freeze note:** The proposal-language below is retained byte-for-byte. The
> metadata above records the accepted frozen state.

## Review Contract

This is the proposed PR-body contract. It is not frozen until the owner or a
maintainer approves it and records the reviewed head plus an immutable contract
revision or hash.

### Goal

Allow an operator-authored baseline cron job to send a scheduled prompt and its
agent response into one exact active, non-expired PR 11 Teams conversation in
Unified or Standalone mode, with required delivery outcomes, Gateway-local
reference resolution, lifecycle reconciliation, no synthetic Teams thread, and
no persistent reference or `serviceUrl` exposure to Core or ACP.

### Non-goals

Agent-writable Teams usercron, `/remind` or any user-created schedule, proactive
app installation or conversation creation, Graph/RSC/delegated permissions,
registry CRUD or discovery, target aliases, catch-up after missed ticks,
automatic retry/backoff, durable outbound queues, new cron expression semantics,
new Teams thread creation, media/card cron payloads, restart-persistent activity
ownership, multi-Gateway coordination, cross-process locking, sovereign-cloud
expansion, and closing unavailable GroupChat/channel or destructive live
matrices are outside PR 12.

### Accepted Residual Risks

Operator config contains the non-secret Teams tenant and conversation IDs plus
the scheduled prompt; filesystem and config access remain the operator's
responsibility. Scheduled activities are intentionally unprompted and PR 12 has
no user opt-out UI. A stale or removed installation can consume one failed
scheduled attempt, and the two-result disable threshold can allow one additional
explicit blocked/not-in-roster attempt before stopping future use. Clock shifts,
timezone changes, process downtime, and hello timing can skip a tick; there is
no catch-up. A Gateway disconnect after an accepted frame can leave delivery
`Unknown`, which suppresses retry but may omit that occurrence. Registry
reconciliation can fail after an authoritative platform outcome, leaving prior
state until later evidence. The registry and topology retain PR 11's
single-writer/single-consumer and filesystem-confidentiality limits.

### Acceptance Criteria

Default and non-Teams cron behavior remains backward compatible; only
operator-owned baseline config can target Teams and agent-writable usercron is
rejected before lookup; Teams config supplies a bounded tenant plus conversation
identity and forbids synthetic thread selection; Core emits an additive
persistent target only after the exact capability and supported topology are
available; old peers and registry-off deployments fail closed before wire, HTTP,
session, or ACP work; Gateway reconstructs and validates the complete
app/tenant/Bot-Framework-channel/conversation key, current tenant allowlist, and
active non-expired record without exposing its stored reference or `serviceUrl`;
one real-ID trigger delivery precedes ACP and all later writes preserve the same
target; Teams creates no scheduler thread; Standalone reconnects through one
stable proxy without a second consumer; Unified and Standalone are semantically
equivalent; `Delivered`, exact consecutive blocked outcomes, other `Rejected`
outcomes, and `Unknown` update or preserve registry state exactly as declared
and never blind-retry; target, prompt, response body, identifier, credential,
and endpoint logging guards hold; and all required automated and separately
authorized live checks pass or are explicitly `SKIPPED` for unavailable or
destructive environments.

### Follow-ups

A separate user-reminder contract may bind the initiating user and trusted scope
and revalidate both at execution. Later work may add operator aliases and
registry audit/CRUD, opt-out controls, external-scheduler ingress, catch-up or a
durable outbox, media/card scheduled payloads, persistent bot-owned activity
reconciliation, encrypted/shared transactional storage, multi-replica
coordination, sovereign-cloud profiles, and safe GroupChat/channel/uninstall
live matrices.

## Consequences

### Positive

- Teams scheduled delivery reuses the trust already proven by PR 11.
- The first platform write gates agent cost and every write retains structured
  delivery semantics.
- Core selects a complete logical target without receiving `serviceUrl` or the
  stored reference.
- Explicit capability negotiation preserves rolling fail-closed behavior.
- Usercron cannot turn agent filesystem access into arbitrary Teams proactive
  authority.

### Negative

- Operators must copy a tenant ID and conversation ID into baseline config.
- `ChannelRef`, capability DTOs, and the mirrored Gateway reply schema gain one
  more additive routing concept.
- Standalone needs a reconnect-aware adapter proxy shared with the scheduler.
- Each proactive write performs a registry lookup and may perform an atomic
  state reconciliation.
- A blocked installation is disabled only after two exact outcomes.

## Alternatives Rejected

1. **Allow `platform = "teams"` in usercron.** The documented agent-writable file
   has no initiating-user/scope binding and would grant arbitrary registry
   selection.
2. **Lookup by conversation ID alone.** PR 11 explicitly requires the complete
   app/tenant/Bot-Framework-channel/conversation identity.
3. **Put `serviceUrl` in `[[cron.jobs]]` or Core.** This bypasses registry state,
   refresh, revocation, endpoint validation, and the established secret boundary.
4. **Reuse `supports_conversation_registry` as send support.** A PR 11 Gateway
   can register but cannot proactively resolve and send; optimistic reuse would
   break rolling compatibility.
5. **Create a second Standalone WebSocket for cron.** Broadcast fan-out would
   create an unsupported second Core consumer and duplicate inbound events.
6. **Create a new Teams conversation at fire time.** It requires different
   authority and platform semantics, cannot create group chats/channels, and
   bypasses the trusted stored route.
7. **Treat every 403 as uninstall evidence.** Authentication/config failures and
   unrelated forbidden operations must not disable a trusted route.
8. **Retry timeout, disconnect, or 5xx automatically.** A POST may already have
   committed, so retry can duplicate a user-visible scheduled activity.
9. **Apply Discord thread creation to Teams.** The persistent conversation
   already represents the Teams routing surface; a synthetic child thread is
   neither portable nor authorized.

## References

- [Microsoft: Send proactive messages](https://learn.microsoft.com/en-us/microsoftteams/platform/bots/how-to/conversations/send-proactive-messages)
- [Microsoft: Send and receive targeted messages](https://learn.microsoft.com/en-us/microsoftteams/platform/agents-in-teams/targeted-messages)
- [Microsoft: Conversation events and installation updates](https://learn.microsoft.com/en-us/microsoftteams/platform/bots/how-to/conversations/subscribe-to-conversation-events)
- [Microsoft: Bot Connector authentication](https://learn.microsoft.com/en-us/azure/bot-service/rest-api/bot-framework-rest-connector-authentication?view=azure-bot-service-4.0)
- [OpenClaw Teams proactive send at reviewed revision](https://github.com/openclaw/openclaw/blob/4994f7bacf308269a0770b4a912c44a746cccec7/extensions/msteams/src/sdk-proactive.ts)
- [OpenClaw Teams send-context resolution at reviewed revision](https://github.com/openclaw/openclaw/blob/4994f7bacf308269a0770b4a912c44a746cccec7/extensions/msteams/src/send-context.ts)
- [Hermes Teams adapter at reviewed revision](https://github.com/NousResearch/hermes-agent/blob/00e5a361b60f621ae2246dffdd0a0252895d8493/plugins/platforms/teams/adapter.py)
