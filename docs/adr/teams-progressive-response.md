# ADR: Teams Progressive Edit Response

- **Status:** Implemented; Microsoft 365 Personal success, overflow,
  restart-boundary, reaction-progress, explicit-reply, route-expiry Rejected
  recovery, final-content ACK-loss Unknown, and placeholder-POST ACK-loss
  Unknown subsets verified
- **Date:** 2026-08-08
- **Author:** Neo Hsu
- **Scope:** Microsoft Teams bot-only Milestone 1 / PR 7
- **Related:**
  - [Teams ADR index](README.md#teams-bot-only-decisions)
  - [Teams live-validation tracker](../msteams-live-validation.md)
  - [Gateway capabilities and delivery semantics](gateway-capabilities-and-delivery-semantics.md)
  - [Teams real send acknowledgement](teams-real-send-acknowledgement.md)
  - [Teams bot-owned message mutations](teams-owned-message-mutations.md)
  - [Teams processing-message indicator](teams-processing-indicator.md)
  - [Turn-boundary message batching](turn-boundary-batching.md)

---

## Context

OpenAB already has a platform-neutral post-and-edit streaming path. Teams could
not safely use it before PR 3 and PR 4 because a placeholder POST did not return
a real Bot Connector activity ID and later PUT/DELETE operations had no
operation-specific acknowledgement or bot-ownership boundary.

Those primitives now exist. PR 7 may opt Teams into progressive content, but it
must not reintroduce synthetic IDs, fixed best-effort waits, blind retries, or a
fresh final message after an ambiguous write. It must also preserve D5: the PR 6
processing message and the content placeholder are independent activities and
lifecycles.

## Decision

### Explicit, default-off setting

Add one first-class Teams setting:

```toml
[teams]
streaming = false
```

The environment fallback is `TEAMS_STREAMING`. Missing or malformed environment
values resolve to `false`; malformed TOML values fail config parsing. The
existing generic `[gateway].streaming` setting must not implicitly enable Teams.
Existing deployments therefore remain send-once.

Streaming does not enable reactions, processing messages, attachments, Graph,
RSC, delegated tokens, or new manifest permissions.

### Capability selection and rolling upgrades

Teams progressive response requires all of these primitives:

- a valid Gateway hello;
- required send, edit, and delete acknowledgements;
- `supports_target_message_id`;
- bot-owned edit and delete support; and
- `show_streaming_placeholder = true`.

When configured and all primitives are present, new Core selects internal
`StreamingMode::Edit`. Otherwise it fails closed to `StreamingMode::Disabled`.
Unified selects the same mode only when its in-process Teams adapter provides
the same primitives.

The Gateway hello continues to advertise Teams `streaming_mode = disabled` so
an old Core with an unrelated generic gateway streaming switch cannot begin
streaming merely because Gateway was upgraded first. New Core derives the
opt-in mode from the explicit Teams setting plus the existing primitive flags;
no protocol version or new command is required.

Compatibility behavior is:

| Core | Gateway | Configured Teams result |
| --- | --- | --- |
| old | new | Send-once; new Gateway does not advertise selected Teams streaming. |
| new | old without valid hello | Send-once, fail closed. |
| new | PR 4+ hello with every primitive | Edit streaming may be selected. |
| new | hello missing any primitive | Send-once, fail closed. |
| Unified | embedded Teams adapter | Edit streaming only under the explicit Teams opt-in. |

### One real placeholder per turn

After L1/L2/L3 admission and successful ACP prompt start, Core creates at most
one content placeholder for the turn through the authenticated event route.
Required send ACK must return a non-empty real activity ID. That ID is the only
placeholder target the turn may edit or delete.

A batched turn still runs one ACP turn and therefore creates one placeholder,
anchored to the final event's authenticated `origin_event_id`. Concurrent or
successive turns never share placeholder state. Multi-bot participation keeps
the existing per-turn streaming disable and falls back to send-once.

Placeholder POST outcomes are handled as follows:

- `Delivered` with a real ID: begin progressive edits;
- `Rejected`: no activity was created, so complete the ACP turn and safely use
  the normal send-once final path;
- `Unknown`, required-ACK timeout, or closed ACK channel: do not create another
  placeholder or fresh-send the final answer, because the first POST may have
  committed without returning its ID.

### Coalesced cosmetic edits

The existing edit loop remains the common implementation:

- publish only changed display content;
- coalesce at a minimum 1.5-second interval;
- wait for the negotiated edit ACK budget, never the legacy Feishu 800 ms
  observation window;
- let Gateway perform only its existing explicit short `429 Retry-After`
  bounded retry;
- never retry the same content after a rejected or unknown PUT; a later edit is
  allowed only when newer content supersedes it; and
- stop cosmetic edits after three consecutive failed changed-content writes.

All Teams POST, PUT, DELETE, and reaction writes continue to share the existing
per-conversation write shard. Core aborts and joins the cosmetic edit task before
the authoritative final write so a stale edit cannot overtake finalization.

### Outcome-aware finalization

The first final chunk is authoritative. Core must retain the structured outcome
instead of flattening it to an undifferentiated error.

| Final operation | Required behavior |
| --- | --- |
| Placeholder PUT `Delivered` | Send overflow chunks sequentially. |
| Placeholder PUT `Rejected` | Attempt one placeholder DELETE, then use one fresh POST recovery unless DELETE is `Unknown`. |
| Placeholder PUT `Unknown` | Do not DELETE, retry PUT, or fresh-send. Mark delivery ambiguous. |
| Recovery DELETE `Delivered` | Fresh-send the first final chunk once. |
| Recovery DELETE `Rejected` | Fresh-send once; the rejected delete may leave partial placeholder overlap, but no full final activity exists. |
| Recovery DELETE `Unknown` | Do not fresh-send because deletion may have committed. |
| Recovery POST `Rejected` or `Unknown` | Do not retry. |

An explicit `[[reply_to:...]]` directive remains a deliberate new-message path:
Core sends the quoted final activity first and deletes the placeholder only
after that send is `Delivered`. An unknown quoted POST is not retried and does
not trigger placeholder deletion.

Overflow chunks are sent in order only after the first final chunk is known to
be delivered. Core stops at the first rejected or unknown overflow POST; every
chunk contributes to delivery health. It never skips a failed chunk and sends a
later one.

An ambiguous progressive write returns a delivery error that suppresses the
router's usual fresh warning message. Reactions or a separate processing status
may still show failure, but Core must not turn ambiguity into another Teams
activity.

### Processing-status coexistence

`processing_indicator = "message"` and `streaming = true` may coexist. They
produce two distinct activities:

1. the processing status follows its thinking/tool/terminal lifecycle; and
2. the streaming placeholder contains progressively rendered answer content.

Core marks the processing activity terminal before the authoritative final
content write and clears it only after every final chunk is delivered. A final
delivery failure leaves or updates the separate status to a recognizable
failure state when possible. Neither controller edits or deletes the other's
activity ID.

Reaction preview remains independent. When enabled, queued `👀` receipts stay
permanent while content progress uses the placeholder.

## Security and reliability boundaries

- Trust gates run before placeholder creation.
- Placeholder POST uses only the authenticated process-local event route.
- PUT/DELETE reuse bot-owned activity validation, tenant/conversation matching,
  TTL bounds, and write serialization.
- No placeholder ID survives restart, route expiry, or replica changes.
- `Unknown` is never reclassified as rejection and never causes blind retry or
  fresh-send.
- PR 7 does not claim exactly-once delivery, crash cleanup, replay, durable
  ownership, or multi-consumer work distribution.
- Microsoft commercial public cloud remains the only M0 cloud profile.

## Implementation status (2026-08-08)

The local PR 7 branch now implements the accepted contract:

- `TeamsConfig` resolves `[teams].streaming` with strict `TEAMS_STREAMING`
  fallback and keeps the default off;
- Standalone and Unified apply one shared capability predicate before selecting
  `StreamingMode::Edit`; generic Gateway and Telegram settings cannot opt Teams
  in;
- legacy adapter methods preserve Connector `Rejected` versus `Unknown` through
  typed `WriteFailure` values, while progressive helpers consume structured
  outcomes directly;
- one acknowledged real-ID placeholder drives coalesced cosmetic edits and
  authoritative finalization; the edit task is aborted and joined first;
- same-content PUT is never retried—even when finalization aborts an in-flight
  ACK wait—three consecutive failed changed-content writes stop cosmetic edits,
  and every final/recovery/overflow write is ordered;
- explicit reply and delete-plus-fresh-send recovery obey the outcome table; and
- ambiguous placeholder POST, final PUT, recovery DELETE, or recovery POST
  returns a typed delivery error that suppresses both router warning paths.

Targeted Core and Unified tests cover strict config resolution, default-off and
capability isolation, every primitive gate, the cosmetic edit state machine,
placeholder classification, final PUT/recovery DELETE/recovery POST
combinations, explicit-reply first/overflow failures and post-delivery cleanup
`Rejected` or `Unknown`, ordered overflow, and typed failure propagation. These
tests do not replace the live matrix below.

### Live validation status (2026-08-08 to 2026-08-09)

A rolling deployment paired the clean `31999aa` Claude Core image with the
already-live `e6aefb7` Gateway. The processing-message and reaction-preview
opt-ins remained enabled for the first five Personal probes. The later
reaction-progress, explicit-reply, route-expiry, and ACK-loss probes set
`processing_indicator = "off"` while preserving streaming and reaction preview.
Core and Gateway were healthy with matching non-empty WebSocket tokens at each
verification checkpoint, with one Core WebSocket consumer before and after all
ten Personal probes.

The Personal progressive-success case passed:

- one authenticated read-only-tool prompt created one processing activity and
  one real content placeholder;
- Gateway recorded one queued-reaction add, two activity POSTs, eighteen PUTs,
  and one status DELETE, with no extra final POST;
- the stable content-edit portion advanced at roughly 1.95–2.06-second
  intervals, consistent with the 1.5-second changed-display coalescing floor;
- the operator observed one Teams activity marked `Edited`, the requested tool
  result and complete answer in that same activity, and the exact terminal
  marker `PR7-PERSONAL-OK`; and
- after completion the processing activity was gone while the inbound `👀`
  receipt remained.

The Personal single-overflow case also passed:

- one authenticated long-form prompt produced one processing activity, one
  progressively edited placeholder, and exactly one overflow activity;
- Gateway recorded one queued-reaction add, three activity POSTs in total,
  fifty-three PUTs, and one status DELETE; forty-nine of fifty-two successive
  aggregate edit intervals were between 1.5 and 3 seconds;
- the final transport sequence was two PUTs, the overflow POST, then status
  DELETE, with no rejected, unknown, failed, warning, `429`, or reaction-remove
  outcome; and
- the operator observed exactly two ordered content activities: `[01]` through
  `[15]` in the edited placeholder, then `[16]` through `[22]` and
  `PR7-OVERFLOW-OK` in the overflow activity. No marker was missing, duplicated,
  or reordered, the processing activity cleared, and `👀` remained.

The Personal multiple-overflow case passed:

- one authenticated 36-section prompt produced one progressively edited
  placeholder followed by exactly three overflow activities;
- Gateway recorded one queued-reaction add, five activity POSTs in total, one
  hundred ten PUTs, and one status DELETE; five real activity IDs were recorded,
  and 107 of 109 successive aggregate edit intervals were between 1.5 and 3
  seconds;
- the final transport sequence was two PUTs, three sequential overflow POSTs,
  then status DELETE, with no rejected, unknown, failed, warning, `429`, or
  reaction-remove outcome; and
- the operator confirmed exactly four ordered content activities containing
  every marker from `[01]` through `[36]` without omission, duplication, or
  reordering, followed by `PR7-MULTI-OVERFLOW-OK`. The processing activity
  cleared and `👀` remained.

The Personal Gateway-restart boundary also passed:

- after one processing POST, one placeholder POST, and twenty-eight PUTs, the
  existing Gateway container was intentionally restarted while the turn was
  still streaming;
- for more than one minute after restart, Gateway received no further write
  command, created no activity ID, and sent no fresh answer or warning activity;
- the operator observed the expected non-durable boundary: the processing
  activity remained, the edited placeholder stopped partway through `[14]`,
  `PR7-ROUTE-EXPIRY-OK` never appeared in a bot response, no duplicate or
  warning appeared, and the inbound `👀` remained; and
- Gateway recovered healthy with exactly one Core WebSocket consumer while
  Core and Tunnel remained running. Compose and config hashes were unchanged.

A fresh Personal event after restart proved new-route recovery:

- Gateway recorded one queued-reaction add, two activity POSTs, two PUTs, and
  one status DELETE, with no rejected, unknown, failed, warning, or `429`
  outcome; and
- the operator observed exactly `PR7-POST-RESTART-OK`, the new processing
  activity cleared, the new `👀` remained, and both old orphaned activities were
  left untouched.

A Personal reaction-progress-with-streaming case passed after disabling the
processing-message backend:

- the isolated turn recorded seven reaction adds, four reaction removes, one
  content POST, four content PUTs, and no DELETE, warning, error, rejected,
  unknown, delivery-failure, or `429` outcome;
- the operator observed the permanent queued receipt, transient status
  reactions, `🆗` plus a mood reaction, and `REACTION-PROGRESS-OK` in the same
  edited content activity; and
- no separate `Processing…` activity appeared. The rollout window contained two
  admitted events, so these counts apply only to the later isolated turn.

The Personal explicit-reply case also passed:

- one newly admitted turn recorded four reaction adds, one reaction remove, two
  activity POSTs, one placeholder PUT, and one placeholder DELETE;
- transport ordering was placeholder POST, cosmetic PUT, quoted final POST, then
  placeholder DELETE. The quoted POST was acknowledged before deletion, and no
  quote-target fallback, rejected, unknown, warning, delivery failure, or `429`
  occurred; and
- the operator observed only `PR7-EXPLICIT-REPLY-OK`; the placeholder was gone,
  no duplicate or processing activity remained, and the Personal client rendered
  the official reply transport as a plain message without visual quote chrome.

A bounded Personal route-expired resumed-finalization case passed:

- after an explicit cleanup turn, only Gateway was recreated with a temporary
  two-second route TTL. One no-tool long-form turn admitted exactly once and
  created its real placeholder at +1.102 seconds, before route expiry;
- Gateway returned `Rejected / target_origin_not_found` for cosmetic PUTs at
  +3.039, +4.542, and +6.045 seconds, then for the final PUT at +50.353 and
  recovery DELETE at +50.354. The one fresh-answer POST at +50.355 and the
  subsequent router-warning POST at +50.357 both returned
  `Rejected / route_not_found`;
- no actual Microsoft write occurred after the two-second boundary, and no
  `Unknown`, `429`, or no-consumer outcome occurred. The operator observed only
  the original `...` placeholder: `PR7-ROUTE-EXPIRED-TYPED-OK`, fresh content,
  duplicates, warning activities, and completion reactions were all absent; and
- the orphan was left untouched as required by process-local ownership. The
  environment was restored byte-for-byte to the default 3,600-second TTL by
  recreating only Gateway; Core and Tunnel stayed unchanged, both services were
  healthy, and exactly one Core WebSocket consumer remained.

A bounded Personal final-content ACK-loss case also passed:

- a standard-library WebSocket proxy bound only to the Docker bridge forwarded
  normal traffic and the selected marker-bearing PUT to the unchanged Gateway,
  but dropped its matching ACK. It persisted no token, request ID, channel ID,
  or content; client and Gateway hello negotiation reported one supported
  consumer;
- exactly one admitted no-tool turn created its placeholder at +6.049 seconds
  and made thirteen content edits. The target edit was observed at +35.956, its
  Microsoft PUT completed at +35.959, and the proxy dropped the corresponding
  `Delivered` ACK at +36.846;
- after the selected write, both proxy state and Gateway logs showed zero
  additional content command or transport operation: no retry PUT, DELETE,
  fresh send, or warning send occurred. There was no content rejection, `429`,
  no-consumer failure, or WebSocket reconnect; and
- the operator observed exactly one `Edited` bot activity containing `[01]`
  through `[06]` and `PR7-UNKNOWN-ACK-DROP-OK`, with no duplicate, fresh answer,
  warning activity, or extra placeholder. Four independent stall-reaction
  mapping rejections were recorded as `NEW EVIDENCE`; a later Personal rollout
  verified both corrected mappings without rejection. Neither result changes
  this content outcome. The original config was restored byte-for-byte,
  the proxy and backup were removed, Core returned to a direct connection, and
  Core and Gateway were healthy with one consumer.

A bounded Personal placeholder-POST ACK-loss case also passed:

- a standard-library bridge-only proxy matched only Core's fixed placeholder
  payloads and claimed the target process-wide before forwarding it. It did not
  persist token, request ID, channel ID, or content;
- exactly one admitted no-tool turn recorded the queued reaction at +0.000
  seconds, the target placeholder command at +6.625, the Microsoft content POST
  at +6.688, and the dropped corresponding `Delivered` ACK at +7.409;
- during a 105.810-second post-drop observation, proxy and Gateway evidence
  showed exactly one content POST, zero PUT or DELETE, and no later content
  command, fresh send, or warning send. Five post-target status-reaction
  commands remained independent. There was no Connector rejection, reaction
  rejection, `429`, no-consumer failure, WebSocket reconnect, or process error;
- the operator screenshot showed exactly one bot placeholder rendered as `...`.
  The requested final answer was absent from bot activities, no duplicate,
  warning, or extra placeholder appeared, and only permanent `👀 + 😱`
  remained after the transient reactions cleared; and
- the original config was restored byte-for-byte by recreating only Core.
  Gateway and Tunnel remained unchanged, the proxy and backup were removed,
  both services were healthy, and the direct Core WebSocket consumer returned
  to one.

These observations close only the Personal success, one-placeholder,
coalescing, same-activity finalization, processing/reaction coexistence,
reaction-progress/streaming coexistence, explicit-reply delivered-before-delete,
single- and multiple-overflow delivery, restart-orphan, no-post-restart-write,
fresh-route recovery, explicit Rejected final-PUT/delete/recovery-send
route-expiry, final-content Delivered-ACK-loss Unknown/no-retry, and
placeholder-POST Delivered-ACK-loss Unknown/no-retry subsets. The restart case
itself issued no post-restart write, while the separate bounded TTL and two
ACK-drop injections exercised explicit Rejected and two distinct Unknown
branches. Recovery-DELETE/POST, explicit-reply, and overflow `Unknown` branches,
other cleanup-failure outcomes, observable `429 Retry-After`, and a
production-length turn near the default TTL remain open. GroupChat, Team channel
root, and Team channel reply remain `SKIPPED` because no environment is
available.

## Acceptance criteria

Automated verification must cover:

- config, environment fallback, malformed-value fail-closed behavior, and the
  default-off invariant;
- Teams not inheriting generic Gateway or Telegram streaming settings;
- valid-hello and every-required-primitive capability gating in Standalone;
- identical Unified capability selection;
- one placeholder POST returning and reusing one real activity ID;
- coalescing, changed-content-only writes, three-failure cutoff, and edit-loop
  abort/join before finalization;
- required ACK timeout rather than the legacy 800 ms path;
- final PUT `Delivered`, `Rejected`, and `Unknown` branches;
- recovery DELETE `Delivered`, `Rejected`, and `Unknown` branches;
- no fresh-send or warning activity after ambiguous POST, PUT, or DELETE;
- explicit-reply finalization;
- ordered overflow delivery stopping on first failure;
- processing-message and permanent receipt coexistence; and
- no placeholder side effect before trust admission.

Live Microsoft 365 acceptance requires Personal, groupChat, Team channel root,
and Team channel reply environments. Verify visible incremental replacement,
terminal final content, long-response overflow ordering, processing-status and
reaction coexistence, explicit `429 Retry-After` when observable, and restart or
route-expiry cleanup boundaries. Missing environments remain `SKIPPED`, never
`PASS`; an unobserved `429` remains `NOT OBSERVED`.

## Consequences

### Positive

- Teams gains progressive answer content using already-authenticated Connector
  writes and real activity IDs.
- Explicit outcome handling preserves duplicate safety during transport
  ambiguity.
- Rolling upgrades cannot accidentally enable streaming in an old Core.
- Status, receipts, and content progress remain independently configurable.

### Negative

- Enabled turns add repeated acknowledged PUTs and can increase Connector write
  pressure.
- An ambiguous write may leave a partial placeholder and intentionally suppress
  a fresh final answer.
- Recovery after an explicitly rejected DELETE may show partial placeholder
  overlap beside the complete fresh answer.
- Process restart can orphan a placeholder because state remains intentionally
  non-durable.
