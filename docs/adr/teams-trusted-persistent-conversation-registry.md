# ADR: Teams Trusted Persistent Conversation Registry

- **Status:** Accepted; review contract frozen
- **Date:** 2026-08-19
- **Author:** Neo Hsu
- **Scope:** Microsoft Teams bot-only Milestone 2 / PR 11
- **Contract revision:** `PR11-RC0`
- **Reviewed head:** `30a0f28552bc458773aa0938ea1f908e57881653`
- **Frozen contract SHA-256:** `1b187356bc36d10b5f1721e17ca2bc96ab905a5100d348d08907d0675fda01b4`
- **Frozen by:** owner approval on 2026-08-19
- **Implementation baseline:** `22cd4d4c4de86d29eb545ced91fb639b38a3622c`
- **Related:**
  - [Teams ADR index](README.md#teams-bot-only-decisions)
  - [Teams live-validation tracker](../msteams-live-validation.md)
  - [Teams ephemeral ingress state](teams-ephemeral-ingress-state.md)
  - [Teams typed scope and mention routing](teams-typed-scope-and-mention-routing.md)
  - [Gateway capability and delivery semantics](gateway-capabilities-and-delivery-semantics.md)
  - [Teams real send acknowledgement](teams-real-send-acknowledgement.md)
  - [Basic cron scheduler](basic-cronjob.md)
  - [Review Contract](../review-contract.md)

---

## Context

OpenAB can reply to an authenticated Teams activity only while its bounded
Gateway-local `TeamsIngressRoute` remains available. That route contains the
validated Bot Framework `serviceUrl` and is indexed by an OpenAB event ID. It is
deliberately process-local, expires after `route_ttl_secs`, and disappears when
the Gateway restarts.

PR 12 needs a trustworthy destination for scheduled Teams delivery after the
original turn and ephemeral route have ended. Persisting every JWT-valid
webhook is unsafe because Teams L2 scope and L3 sender identity are decided in
Core, after Gateway publication. Persisting only after an agent reply is also
incorrect: a trusted conversation remains a valid destination when a command
short-circuits, an attachment is rejected, the ACP backend fails, or the turn is
cancelled.

The trust and secret boundary is therefore split:

- Gateway alone validates Bot Framework JWT, tenant, endpoint, and route fields
  and retains `serviceUrl`;
- Core alone has the authoritative shared L2/L3 Allow decision; and
- neither Core nor an ACP child may receive a persistent conversation
  reference or `serviceUrl`.

PR 11 creates the registry and the post-trust promotion handshake. It does not
send proactive messages or schedule work.

## Constraints

- Existing deployments must remain behaviorally unchanged unless an operator
  configures a registry path.
- A denied, malformed, unauthenticated, cross-tenant, or expired route must
  never create or refresh a persistent record.
- The registry is routing authority and must be treated as sensitive state even
  though it contains no bot credential or message body.
- `serviceUrl` remains Gateway-local and must not appear in Gateway wire events,
  ACP input, command responses, or application logs.
- Standalone and Unified mode must apply the same promotion and storage rules.
- M0 still supports one Gateway process and one direct Core consumer; PR 11 is
  not a distributed registry or durable inbox.

## Prior Art and Industry Research

Research was performed against immutable source revisions on 2026-08-19.

### Microsoft Teams and Bot Framework

Microsoft requires a bot to retain a `conversationId` or
`conversationReference` for out-of-context delivery and recommends using the
`serviceUrl` from the incoming activity. The app must already be installed in
the target scope. A blocked or uninstalled bot may receive HTTP 403 with
`MessageWritesBlocked`; Teams also emits authenticated `installationUpdate`
activities with `action = add` or `remove`.

OpenAB adopts the incoming-reference and uninstall-signal model, but adds its
own shared L2/L3 promotion gate because JWT validation alone is not OpenAB user
or scope authorization. PR 11 does not use Microsoft Graph to install the app
or discover new conversations.

### OpenClaw

Reviewed revision:
[`4994f7bacf308269a0770b4a912c44a746cccec7`](https://github.com/openclaw/openclaw/tree/4994f7bacf308269a0770b4a912c44a746cccec7).

OpenClaw's Teams plugin stores conversation references in keyed SQLite state,
hashes the conversation ID for its storage key, bounds retained conversations,
uses a one-year TTL, merges sparse refreshes, and validates stored
`serviceUrl` hosts before proactive use:

- [`conversation-store-state.ts`](https://github.com/openclaw/openclaw/blob/4994f7bacf308269a0770b4a912c44a746cccec7/extensions/msteams/src/conversation-store-state.ts)
- [`conversation-store-helpers.ts`](https://github.com/openclaw/openclaw/blob/4994f7bacf308269a0770b4a912c44a746cccec7/extensions/msteams/src/conversation-store-helpers.ts)
- [`bot-framework-service-url.ts`](https://github.com/openclaw/openclaw/blob/4994f7bacf308269a0770b4a912c44a746cccec7/extensions/msteams/src/bot-framework-service-url.ts)

Its normal admitted-message path asynchronously upserts the reference after
access checks, although its pairing path intentionally stores a reference for a
not-yet-allowlisted DM. OpenAB adopts bounded versioned storage, sparse-field
refresh, and endpoint revalidation. It diverges by prohibiting pairing or any
other denied activity from promotion, keying by app plus tenant plus Bot
Framework channel plus conversation, and recording disabled/revoked state
rather than exposing every stored route as immediately usable.

### Hermes Agent

Reviewed revision:
[`00e5a361b60f621ae2246dffdd0a0252895d8493`](https://github.com/NousResearch/hermes-agent/tree/00e5a361b60f621ae2246dffdd0a0252895d8493).

Hermes keeps Teams `ConversationReference` objects in an in-memory `chat_id`
map for cards and captures them before its shared `handle_message` admission.
The map disappears on restart. Separate-process cron instead requires an
operator-configured home conversation, tenant, and service URL; that path
allowlists service hosts and validates conversation IDs:

- [`plugins/platforms/teams/adapter.py`](https://github.com/NousResearch/hermes-agent/blob/00e5a361b60f621ae2246dffdd0a0252895d8493/plugins/platforms/teams/adapter.py)

OpenAB adopts the explicit endpoint and identifier validation but not the
pre-admission cache or static global home route. Those approaches cannot prove
that a dynamically observed conversation passed OpenAB's shared L2/L3 gate and
do not provide restart-safe per-conversation authority.

## Decision

### Opt-in configuration

Persistence is disabled when `teams.conversation_registry_path` is absent or
empty. This preserves all existing route and filesystem behavior.

When configured, PR 11 resolves:

| Setting | Default when enabled | Purpose |
| --- | ---: | --- |
| `conversation_registry_path` | none | Registry JSON file; absence disables the feature |
| `conversation_registry_max_entries` | `1000` | Independent persistent-record cap |
| `conversation_registry_ttl_secs` | `31536000` | One-year active/disabled retention window |

Standalone environment fallbacks are
`TEAMS_CONVERSATION_REGISTRY_PATH`,
`TEAMS_CONVERSATION_REGISTRY_MAX_ENTRIES`, and
`TEAMS_CONVERSATION_REGISTRY_TTL_SECS`.

A relative path resolves beneath `$HOME/.openab/`; an absolute path is accepted
as an explicit operator choice. Empty components, `.`/`..`, NUL, and any
existing symlink component are rejected. Helm does not silently create a new
Gateway PVC: Standalone operators must mount durable storage explicitly, while
Unified deployments may place the file on their existing HOME volume.

### Versioned record

The file has a closed top-level schema and records a generation number plus a
bounded list of entries. Each entry contains only:

- schema version;
- bot app ID;
- tenant ID;
- Bot Framework channel ID;
- conversation ID and canonical type;
- validated `serviceUrl`;
- optional Team and Teams channel IDs;
- `last_validated_at` and `updated_at` wall-clock timestamps;
- `active`, `disabled`, or `revoked` state;
- a bounded reason code and consecutive forbidden-write count.

No sender ID, user display name, message/activity ID, message text, attachment,
credential, OAuth token, or agent/session identifier is persisted. Configuration
accepts `1..=10000` entries; the serialized file is independently capped at 16
MiB. App, tenant, Bot Framework channel, conversation type, and reason fields
are capped at 256 UTF-8 bytes; conversation, Team, and Teams channel IDs at
2048 bytes; and the already endpoint-validated service URL at 4096 bytes.

The composite identity is:

```text
(app_id, tenant_id, bot_framework_channel_id, conversation_id)
```

Lookup always requires the complete identity. Conversation IDs alone are never
global keys.

### Trust-confirmed promotion

Gateway advertises an additive Teams capability only when the registry is
configured, safely opened, and the supported single-consumer topology is in
use. New Core treats an absent capability as persistence unavailable and sends
no new command. Old Core and old Gateway combinations retain process-local
behavior.

After structural admission and shared L2/L3 `Allow`, Core submits a bounded
`register_conversation` Gateway command before command, attachment, session, or
agent work can determine the turn outcome. The command carries only the
existing origin event ID and logical channel correlation. It never carries a
`serviceUrl` or serialized reference.

Gateway resolves the origin event ID back to the still-valid authenticated
`TeamsIngressRoute`, verifies the reply channel and single-consumer topology,
and atomically upserts that route into the persistent registry. Missing,
expired, evicted, cross-conversation, or capability-mismatched routes are
rejected before filesystem mutation.

Standalone registration runs in a tracked bounded task outside the WebSocket
reader because its correlated response can only be dispatched by that reader.
Unified invokes the same Gateway method in process. Registration is independent
from ACP success and is allowed for trusted recognized commands, ordinary
turns, and trusted turns that later become empty after mention cleanup.

A storage failure does not retroactively reject the already authenticated
inbound message or prevent its current reactive turn. It returns a correlated
`Rejected` or `Unknown` registration outcome, leaves no new usable record, and
is never blindly retried. A later independently authenticated inbound activity
may safely attempt a fresh upsert.

### Refresh and state transitions

Only a newly authenticated ephemeral route plus a new shared L2/L3 Allow may
refresh address fields or `last_validated_at`:

```text
Absent   -- trusted inbound + committed write --> Active
Active   -- trusted inbound + committed write --> Active (refreshed)
Disabled -- trusted inbound + committed write --> Active (re-enabled)
Revoked  -- trusted inbound + committed write --> Active (re-installed proof)
```

Gateway-local delivery reconciliation exposes transitions for PR 12:

- two consecutive explicit blocked/not-in-roster 403 outcomes disable an active
  record;
- a successful proactive write clears the consecutive forbidden count;
- 429, 5xx, timeout, disconnect, and ambiguous outcomes do not disable or
  refresh a record; and
- an authenticated, tenant-allowed `installationUpdate` with `remove` or
  `remove-upgrade` marks an existing matching record revoked without creating a
  new record.

An `installationUpdate add` does not activate a route by itself because it has
not passed user L3 admission. A subsequent trusted inbound activity may
reactivate the record. PR 11 records and tests these transitions; PR 12 is the
first caller of delivery reconciliation.

### Filesystem transaction and recovery

All mutations are serialized by one registry lock and follow
clone → validate → write temporary file → flush → atomic rename → parent
flush → publish in-memory state. Readers never observe a candidate state before
its durable commit.

On Unix, newly created directories are mode `0700` and the registry and
temporary files are mode `0600`. Existing registry permissions are tightened
before use. The final file, temporary file, and every existing path component
must be regular/non-symlink objects of the expected type. Record fields, entry
count, and total JSON bytes are bounded before allocation or replacement.

Malformed JSON, an unknown schema version, an oversized file, unsafe path, or
permission failure makes the persistent capability unavailable and does not
replace the existing file. Reactive Teams messaging continues with the current
process-local route contract, while health/logging reports a content-free
registry initialization error.

A crash before rename leaves the prior generation authoritative. Startup
ignores and safely removes only this registry's own validated temporary-file
pattern; unrelated files are never touched. No automatic migration from an
unknown future schema is attempted.

### Capacity and retention

Expired active or disabled entries are removed during load and mutation.
Revoked tombstones are retained within the same hard cap so a restart does not
silently erase the last known platform revocation before fresh trusted evidence
arrives. At capacity, the oldest expired, then disabled, then active record may
be evicted deterministically. Revoked records are not evicted to admit a new
key; saturation rejects the new promotion and emits a count-only warning.

This registry is not shared between replicas. Two Gateway processes must not
write the same path. PR 11 performs no cross-process locking and advertises no
persistent capability when the existing topology report is unsupported.

### Observability and privacy

Logs and tests may expose schema/generation, aggregate entry/state counts,
operation class, result class, elapsed time, and bounded reason codes. They must
not expose app, tenant, conversation, Team/channel, activity, sender, full path,
or service URL values. Filesystem tests use synthetic identifiers only.

The registry is never mounted into or passed through the agent subprocess
environment. Core and ACP observe only registration capability and the
correlated outcome.

## Compatibility and rollout

- Missing configuration means no disk read/write and no advertised capability.
- New Gateway with old Core never receives promotion and remains process-local.
- New Core with old or unavailable Gateway sees capability false and sends no
  unsupported command.
- Registry state is Gateway-local; rolling Core replacement does not require a
  file migration.
- A Gateway rollback leaves the versioned file untouched. The old binary does
  not know its path unless separately configured.
- Enabling Standalone persistence requires an operator-owned durable mount and
  a rollback backup. It does not recreate Core or change the Teams app
  manifest.

## Validation Plan

Automated coverage must include:

1. versioned round-trip, stable composite keys, sparse refresh, and complete
   record-field bounds;
2. absent-path no-op defaults and config/env/Unified/Standalone equivalence;
3. `0600`/`0700`, traversal and symlink rejection, temporary-file isolation,
   corrupt/unknown/oversized file fail-closed behavior, and old-or-new recovery
   across an interrupted write;
4. deterministic TTL/capacity behavior and revoked-tombstone saturation;
5. no promotion for structural, tenant, typed L2, L3, malformed-scope, expired
   route, cross-conversation, or unsupported-topology rejection;
6. promotion before command/attachment/session/agent side effects and
   independence from ACP failure;
7. correlated Standalone response without WebSocket reader deadlock, timeout
   retry, or unsolicited old-peer response;
8. Unified and Standalone promotion parity;
9. refresh/reactivation, consecutive blocked-403 disable, successful-write
   reset, ambiguous-outcome no-disable, and authenticated uninstall revocation;
10. serialization/logging guards proving that route identifiers, `serviceUrl`,
    messages, and credentials do not cross into Core, ACP, or logs; and
11. changed-line formatting, targeted Core/Gateway/platform-schema tests,
    Clippy, config documentation, relative links, secret scanning, and
    `git diff --check`.

A separately authorized Microsoft 365 acceptance may enable a temporary
registry path, send one trusted Personal activity, verify a sanitized active
count, recreate Gateway only, verify the same generation reloads, then restore
byte-exact configuration. GroupChat/channel, installation removal, and blocked
403 remain `SKIPPED` unless safe environments and explicit destructive-test
authorization exist. Raw records and identifiers must not be retained as live
evidence.

## Implementation Status

`[IMPLEMENTED — automated 2026-08-19]` The implementation remains default-off
and adds no proactive send path. Gateway owns a new versioned registry module
with complete composite keys, sparse trusted refresh, active/disabled/revoked
state, one-year default retention, deterministic capacity handling, 16 MiB
serialization cap, atomic replacement, Unix `0600`/`0700`, symlink/traversal
rejection, and Windows `ReplaceFileW` replacement. Persisted records omit
sender, message, activity, event, credential, and agent/session data.

`[IMPLEMENTED — trust and rolling protocol]` Gateway advertises the additive
capability only when the configured store opens safely. Core issues one
correlated `register_conversation` command only after structural, typed L2, and
L3 Allow; old/untyped events and denied scopes do not issue it. Standalone runs
each Teams event in a tracked task outside the WebSocket reader, awaits the
correlated registration outcome before command or agent side effects, and reaps
completed tasks; Unified calls the same Gateway handler. Missing capability,
unsupported topology, missing or expired origin route, and cross-conversation
correlation fail closed without filesystem mutation or retry.

`[IMPLEMENTED — lifecycle]` A fresh trusted inbound route inserts, refreshes, or
reactivates a record independently of command, attachment, session, or ACP
success. Authenticated tenant-allowed `installationUpdate remove` marks an
existing record revoked and never creates one. Two explicit blocked outcomes,
success reset, and active non-stale lookup are implemented as the PR 12
reconciliation interface; no ambiguous outcome changes state.

Automated gates pass for Core no-default and default suites (571 and 775 tests,
excluding only the pre-existing macOS `/bin/false` fixture), Gateway Teams (122
plus 2 config-first tests), Unified Teams (49), platform-schema (15), Helm
disabled and explicit-registry rendering/lint, changed-line formatting,
shipping-target Clippy, links, secret scanning, LSP, and `git diff --check`.
Full Windows target checking is environment-blocked by the absent MinGW compiler
after the Rust std target installed; the `ReplaceFileW` branch was separately
type-checked against `windows-sys 0.61.2`.

`[LIVE VERIFIED 2026-08-20 — Personal promotion ordering and restart
persistence]` The first bounded Personal command probe against implementation
`00e5162574f0bd70c0f240b66cf15db81acd54f7` exposed a Standalone scheduling
race: the one content write preceded the registration request. That probe was
classified FAIL and the canonical environment automatically rolled back. Fix
`5daf151123176eeda547b9de6decfa06def517fd` moved every Standalone Teams event
onto the detached event processor, added task reaping and a blocking ordering
regression test, and passed the complete automated matrix again.

After the Core-first fix rollout, the retained generation-1 active record loaded
across a Gateway-only recreation. One independently authenticated Personal
command then produced exactly `trusted inbound → registration request →
registry commit → content request → content write`; there was one refresh, one
content write, and zero mutation, reaction, task failure, `Rejected`, `Unknown`,
socket error, or agent process. The closed schema, complete composite key,
active count, generation transition to 2, `0600` file, `0700` directory, valid
Gateway-local endpoint and absence of forbidden fields all passed sanitized
inspection. UI contained one user activity and one command response with no
duplicate, placeholder, or extra activity; the screenshot and displayed text
were inspected in place and not retained. A final Gateway-only recreation
reloaded the same generation-2 active record while Core and Tunnel stayed
unchanged; health, restart count 0, equal non-empty tokens, direct consumer 1,
and a 30-second zero-event/zero-write soak passed. The accepted PR 11 deployment
remains enabled through an explicit mode-`0600` override while base compose,
environment and config files remain byte-identical. GroupChat/channel,
installation removal, and blocked-403 live cases remain `SKIPPED` for unavailable
or destructive environments.

> **Freeze note:** The proposal-language below is retained byte-for-byte. The
> metadata above records the accepted frozen state.

## Review Contract

This is the proposed PR-body contract. It is not frozen until the owner or a
maintainer approves it and records the reviewed head plus an immutable contract
revision or hash.

### Goal

Create an opt-in, versioned, bounded, filesystem-safe Teams conversation
registry that promotes only JWT-valid routes which Core has admitted through
shared L2/L3 trust, survives a Gateway restart, refreshes only from new trusted
inbound evidence, records disable/revocation state, and never exposes the
persistent reference or `serviceUrl` to Core or ACP.

### Non-goals

Sending proactive messages, Teams cron/reminders, a user-facing registry CRUD
command, Graph app installation or discovery, RSC/ambient reading, a durable
inbound queue, restart-persistent activity ownership or dedupe, multi-replica
coordination, cross-process file locking, encryption at rest, sovereign-cloud
expansion, and closing unavailable GroupChat/channel or destructive uninstall
live environments are outside PR 11.

### Accepted Residual Risks

The opt-in JSON file is protected by filesystem permissions but is not
encrypted; a principal able to read the Gateway account or mounted volume can
read its routing identifiers and service URL. Reactive turns continue when a
background promotion fails, so a trusted conversation may temporarily lack a
persistent route; correlated outcomes and count-only diagnostics make that
visible, and a later independent inbound activity may promote it. Wall-clock
changes can affect TTL ordering. The store is safe only for one Gateway writer,
and uninstall evidence can be delayed or absent until a later explicit 403 or
trusted reinstallation activity. Non-Unix deployments rely on the containing
directory's ACL rather than POSIX mode bits.

### Acceptance Criteria

Persistence is disabled by default; configured paths and records pass the
specified traversal, symlink, permission, size, schema, atomicity, recovery,
TTL, and capacity gates; the complete app/tenant/channel/conversation identity
is enforced; only post-structural and post-L2/L3 Allow events can issue a
capability-negotiated correlated promotion; Gateway derives every persisted
field from its authenticated ephemeral route rather than Core input; denied or
cross-scope events perform no filesystem mutation; registration does not depend
on ACP success or deadlock the Standalone reader; Unified and Standalone are
semantically equivalent; refresh, disable, reactivation, and authenticated
uninstall revocation follow the declared state machine; unsupported rolling
pairs preserve process-local behavior; persistent references and service URLs
never reach Core, ACP, responses, or logs; and all required automated and
separately authorized live checks pass or are explicitly `SKIPPED` for
unavailable or destructive environments.

### Follow-ups

PR 12 may consume only active, non-stale references for Teams cron and must feed
its classified delivery outcomes back into the registry. Later work may add an
operator CRUD/audit interface, encryption or an OS key store, cross-process
locking or a transactional shared database, durable inbound/outbound queues,
persistent bot-owned activity reconciliation, sovereign-cloud endpoint sets,
and safe GroupChat/channel/uninstall live matrices.

## Consequences

### Positive

- Restart-safe Teams destinations inherit OpenAB's existing L2/L3 trust rather
  than JWT validity alone.
- Gateway retains full ownership of service URLs and persistent route data.
- PR 12 receives an explicit active/disabled/revoked lookup contract instead of
  reconstructing routes from session IDs.
- Default deployments gain no new filesystem side effect.
- Atomic versioned storage gives rollback and corruption behavior a testable
  boundary.

### Negative

- One trusted inbound event now creates an additional asynchronous control
  exchange when persistence is enabled.
- A JSON rewrite is proportional to the bounded registry size.
- Standalone operators must provide a durable Gateway mount explicitly.
- The one-writer restriction prevents active-active Gateway replicas from
  sharing this file.
- Filesystem permissions protect confidentiality only as strongly as the
  Gateway account and volume.

## Alternatives Rejected

1. **Persist every JWT-valid webhook in Gateway.** This bypasses Core L2/L3 and
   turns denied conversations into proactive authority.
2. **Persist only after a bot reply succeeds.** Commands, ACP failures, and
   cancelled turns would fail to register otherwise trusted conversations.
3. **Send the full conversation reference to Core.** This leaks `serviceUrl`
   across the established Gateway-local boundary and risks agent exposure.
4. **Infer a route from Core session keys.** Session identifiers do not contain
   authenticated service URL, tenant, app, or install-state evidence.
5. **Use only a static home channel.** It cannot represent per-conversation
   trust, refresh, disable, or revocation and invites cross-scope mistakes.
6. **Enable a default HOME file automatically.** Existing deployments would
   gain a new sensitive persistent side effect without operator opt-in or a
   guaranteed durable Gateway mount.
7. **Use SQLite in PR 11.** A single-writer bounded registry does not yet need a
   new database dependency; atomic JSON is inspectable and sufficient. A shared
   transactional store remains the multi-replica follow-up.
8. **Delete on the first 403.** A single response may be transient or
   misclassified; bounded consecutive evidence preserves the record while
   stopping future use after sustained explicit rejection.

## References

- [Microsoft: Send proactive messages](https://learn.microsoft.com/en-us/microsoftteams/platform/bots/how-to/conversations/send-proactive-messages)
- [Microsoft: Conversation events and installation updates](https://learn.microsoft.com/en-us/microsoftteams/platform/bots/how-to/conversations/subscribe-to-conversation-events)
- [Microsoft: Bot Connector authentication](https://learn.microsoft.com/en-us/azure/bot-service/rest-api/bot-framework-rest-connector-authentication?view=azure-bot-service-4.0)
- [Microsoft: Bot Connector REST API](https://learn.microsoft.com/en-us/azure/bot-service/rest-api/bot-framework-rest-connector-api-reference?view=azure-bot-service-4.0)
- [OpenClaw Teams conversation store at reviewed revision](https://github.com/openclaw/openclaw/tree/4994f7bacf308269a0770b4a912c44a746cccec7/extensions/msteams/src)
- [Hermes Teams adapter at reviewed revision](https://github.com/NousResearch/hermes-agent/blob/00e5a361b60f621ae2246dffdd0a0252895d8493/plugins/platforms/teams/adapter.py)
