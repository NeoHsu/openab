# ADR: Teams Budget-Aware Formatting and Ordered Long Messages

- **Status:** Implemented; automated verification and frozen-contract Personal live acceptance complete
- **Date:** 2026-08-10
- **Author:** Neo Hsu
- **Scope:** Microsoft Teams bot-only Milestone 1 / PR 9
- **Contract freeze:** `PR9-RC1`
- **Owner decision:** Accepted 2026-08-10
- **Reviewed head:** `c80272d`
- **Contract SHA-256:** `304e1d1d0abae08ed2e28d6aadb38e9843d92fc8c5ba4c8cd603a254206f9118`
- **Hash range:** UTF-8 bytes from `## Review Contract` through the byte before
  `## Consequences` in reviewed head `c80272d`
- **Related:**
  - [Teams ADR index](README.md#teams-bot-only-decisions)
  - [Teams live-validation tracker](../msteams-live-validation.md)
  - [Gateway capabilities and delivery semantics](gateway-capabilities-and-delivery-semantics.md)
  - [Teams real send acknowledgement](teams-real-send-acknowledgement.md)
  - [Teams progressive edit response](teams-progressive-response.md)
  - [Multi-platform adapters](multi-platform-adapters.md)

---

## Context

At the PR 9 design baseline, OpenAB advertised Teams with a conservative
4,096-character message limit. Core converted every negotiated non-character
`MessageLimit` into an even smaller character count before calling
`format::split_message`. This was a safe
Milestone 0 default, but it does not model the Teams platform contract:

- Microsoft documents an approximate 100 KB agent-message limit;
- the size includes message text, image links, mentions, and reactions encoded
  as UTF-16, but excludes base64-encoded images;
- Microsoft recommends keeping the message itself within 80 KB for reliable
  delivery; and
- an oversized message returns HTTP 413 with `MessageSizeTooBig`.

The existing capability schema already has additive `characters`, `bytes`,
`utf16_bytes`, and `unlimited` variants. The missing work is exact budget-aware
splitting and a Teams capability value that reflects the documented unit.

Teams receives OpenAB content as text-only Bot Framework activities with
`textFormat = markdown`. Microsoft documents only a subset of Markdown and
states that text-only messages do not support tables. Rich cards likewise do
not add Markdown-table support. OpenAB already has a table pre-pass whose default `code` mode converts a
Markdown table to an aligned fenced block before message splitting, but at that
baseline the Teams setup guide recommended bypassing the fallback with
`tables = "off"`.

Long-message delivery also has two different safety levels. Structured Teams
progressive finalization already waits for each required ACK, sends overflow in
order, and stops on the first rejected or unknown write. The ordinary
send-once branch awaits each `Result`, but continues with later chunks after an
earlier failure. That can show a suffix without the missing middle and does not
report a precise partial-delivery boundary.

## Decision

### 1. Teams advertises an exact UTF-16 byte budget

The Teams capability in both Standalone Gateway hello and Unified mode will be:

```text
MessageLimit::Utf16Bytes { max: 80_000 }
```

`80_000` is deliberately decimal, not `80 * 1024`. It follows Microsoft's
recommended 80 KB implementation target rather than treating the approximate
100 KB rejection threshold as a guaranteed text allowance.

For this limit, Core measures a string as:

```text
utf16_bytes(text) = 2 * text.encode_utf16().count()
```

A BMP scalar therefore costs two bytes and a supplementary-plane scalar costs
four. The limit is not a Unicode-scalar, grapheme, UTF-8-byte, or display-column
count. Table rendering and final display composition happen before the budget
is applied, so their expanded output is included.

OpenAB's current Teams content activity does not emit outbound mention entities,
cards, or inline base64 images. If those fields are added later, their encoded
size must receive an explicit reserve or a lower text budget before they share
this capability. PR 9 does not infer authenticated mentions from plain text.

### 2. Core gains one budget-aware splitter

Keep `format::split_message(text, character_limit)` as the compatibility wrapper
for existing direct callers. Add an internal splitter driven by the negotiated
`MessageLimit` with these unit definitions:

| Limit | Measurement |
| --- | --- |
| `characters` | Unicode scalar count, preserving current behavior |
| `bytes` | UTF-8 byte length |
| `utf16_bytes` | UTF-16 code units multiplied by two |
| `unlimited` | One unchanged chunk |

The splitter must preserve the existing structural behavior:

- prefer newline boundaries, then whitespace boundaries;
- preserve valid UTF-8;
- keep an extended grapheme cluster together whenever that cluster fits in an
  empty chunk;
- if one grapheme is larger than the budget, fall back only to Unicode-scalar
  boundaries; and
- fail before any final-content write if even one scalar cannot fit the
  advertised non-zero budget.

Fenced code blocks remain balanced independently in every chunk. The complete
opener, including its language tag, is repeated after a split; synthetic close
and reopen markers are included in the selected unit's budget. A zero limit or
an otherwise unsplittable non-empty value is an error, not an infinite loop,
truncation, invalid UTF-8, or oversized final-content write. A streaming turn
may already own its acknowledged placeholder; that existing activity follows
the PR 7 failure lifecycle and is never converted into a blind fresh send.

The 1.5-second cosmetic Teams edit path may retain its existing conservative
character preview. Authoritative final PUT/POST chunks use the exact negotiated
budget. This keeps intermediate writes safely below the limit without widening
PR 9 into a streaming-preview redesign.

### 3. Markdown remains text-only and tables use the existing fallback

Teams outbound activities continue to set `textFormat = markdown`. PR 9 does
not create Adaptive Cards or rich cards.

OpenAB preserves the agent's Markdown source except for the existing configured
table conversion:

- `tables = "code"` remains the default and recommended Teams setting;
- `tables = "bullets"` remains an accessibility-oriented fallback;
- `tables = "off"` remains an explicit operator bypass, but raw Markdown tables
  are not claimed to render as tables in Teams; and
- Teams continues to report `renders_native_tables = false` in both deployment
  modes.

The Teams setup documentation will stop recommending `tables = "off"`.
Mention-looking text and Markdown links are not rewritten, dropped, or copied
into later chunks; an individual token longer than the whole budget may still
be split at a valid Unicode boundary. Existing Discord mention-footer
propagation is unchanged and is not applied to Teams. Headings, lists,
strikethrough, and other Markdown remain subject to Microsoft's published
desktop/iOS/Android support differences. PR 9 does not rewrite them into a new
rich-message schema or claim identical presentation across clients.

### 4. Required-ACK chunk delivery is sequential and terminal

Core builds the complete final chunk list before the first platform write. When
the resolved capability requires send ACKs, every POST is delivered through an
outcome-preserving method and the sequence obeys:

1. Send chunk `N` only after chunk `N - 1` is `Delivered`.
2. A delivered POST requires a non-empty real activity ID.
3. Stop at the first `Rejected` or `Unknown`; never skip it and send a suffix.
4. Never retry a rejected or unknown POST in Core. In particular, the existing
   Teams rule that records a 429 `Retry-After` without retrying POST remains
   unchanged.
5. An `Unknown` terminal outcome suppresses retry, fresh-send, cleanup, and the
   router's warning activity because the selected chunk may have committed.
6. A `Rejected` terminal outcome may use the existing single warning route,
   because rejection is explicit, but it does not resume the chunk sequence.

The delivery result records, without message content or activity IDs:

- total chunk count;
- number known delivered;
- zero-based failed chunk index; and
- terminal outcome kind and sanitized code.

If at least one earlier chunk was delivered, the error is explicitly classified
as partial delivery. Already-delivered activities are not deleted or edited in
an attempted rollback. Processing status and reaction progress become failed,
and status is cleared only after every final chunk is delivered.

This rule applies to ordinary send-once, explicit-reply-first, progressive
overflow, and rejected-placeholder recovery paths when required send ACK is
available. Existing progressive helpers already implement the ordering and
ambiguity rules; PR 9 unifies the send-once branch with that behavior rather
than adding a second Teams-specific retry loop.

### 5. Rolling compatibility remains fail closed

| Core | Gateway | Result |
| --- | --- | --- |
| old Core without hello | new Gateway | Legacy behavior; Gateway accepts the first reply and sends no unsolicited control requirement. |
| capability-aware old Core | new Gateway | Decodes the existing `utf16_bytes` variant and uses its conservative quarter-size character bound; still safe, but not exact. |
| new Core | old Gateway or no valid hello | Existing `characters = 4096` legacy limit and legacy delivery semantics. |
| new Core | new Gateway | Exact 80,000 UTF-16-byte split plus required-ACK ordered delivery. |
| new Unified | embedded Teams adapter | Same exact budget and delivery semantics as new↔new Standalone. |

A valid hello remains authoritative. Missing Teams capabilities in a valid hello
do not fall back optimistically. Protocol version stays v1 because the
`utf16_bytes` wire variant was introduced before PR 9.

### 6. Observability is content-free

One finalization summary may record platform, total chunks, delivered chunks,
failed index, outcome kind, and sanitized error code. It must not log message
content, activity IDs, conversation IDs, request IDs, URLs, tokens, or serialized
Connector bodies.

A Microsoft HTTP 413 remains `Rejected / message_too_large`. It is evidence that
the conservative target was insufficient for that activity shape, not a reason
to retry the same body or silently change the limit during the turn.

## Security and reliability boundaries

- Trust admission, route ownership, tenant/conversation checks, and write
  serialization are unchanged.
- No Graph, RSC, delegated token, Adaptive Card permission, or manifest
  permission is added.
- POST `Unknown` is never retried or converted into a fresh warning activity.
- Partial delivery is not transactional; delivered prefix activities may remain
  when a later chunk fails.
- The feature does not claim exactly-once delivery, crash replay, durable
  ownership, or multi-consumer work distribution.
- Microsoft commercial public cloud remains the only supported Teams profile.

## Implementation status (2026-08-12)

PR 9 now implements the frozen `PR9-RC1` contract:

- Core maps all four existing `MessageLimit` variants into one exact budget
  splitter while retaining the character-limit compatibility wrapper.
- UTF-8, UTF-16, grapheme, whitespace, newline, and fenced-code accounting are
  measured in the selected unit; an impossible scalar budget fails before a
  final-content write.
- Standalone and an available Unified Teams adapter advertise
  `utf16_bytes = 80_000`; old Gateway, no-hello, and unavailable Unified paths
  keep the 4,096-character fallback.
- Required-ACK send-once, explicit reply, progressive overflow, and recovery
  share ordered delivery helpers. The first non-delivered outcome stops later
  chunks, and failure metadata contains only bounded counts and a sanitized
  code.
- Teams continues to send text-only `textFormat = markdown`; table conversion
  occurs before exact splitting and Teams does not claim native tables.

The local regression gate passed 795 Core library tests (with the documented
pre-existing `/bin/false` case skipped), 466 Gateway library tests, and 48
Unified binary tests. Core, Gateway, and Unified Clippy passed with
`-D warnings`.

A controlled Microsoft 365 Personal subset subsequently passed against canonical
`linux/amd64` PR 9 Core and Gateway binaries. One table event rendered the
default aligned fenced-code fallback in a single activity. A deterministic,
offline ACP fixture then supplied an 82,020-UTF-16-byte fenced response; Teams
showed three ordered, balanced code-block activities with the ASCII body,
BMP-plus-supplementary tail, and permanent queued receipt intact. The fixture
changed only the ACP response source; the canonical OpenAB binary hash remained
unchanged.

A separate one-shot bridge probe targeted the middle overflow POST of a
162,038-UTF-16-byte three-chunk fixture. Microsoft delivered the target chunk,
its Delivered ACK alone was withheld from Core, and the following observation
window contained zero content commands: no suffix POST, retry, DELETE, cleanup,
or warning activity. Teams UI showed only the delivered prefix and target
marker; the suffix and end markers were absent. The direct Gateway connection
was then restored byte-for-byte, with Gateway and Tunnel containers unchanged
and all temporary proxy artifacts removed. Runtime filtering hid the Core
Unknown and `batch dispatched` records, so those log-only markers remain
`NOT OBSERVED`; the independent proxy, transport, timeout, and UI evidence
establishes the exercised Unknown branch.

A final deterministic Personal fixture supplied 239,964 UTF-16 bytes spanning
ASCII, BMP, and supplementary-plane emoji. Core produced four budget-compliant
content chunks. The transport sequence was placeholder POST, final PUT, one
delivered overflow POST, one rejected overflow POST, and the existing single
Rejected-warning POST. Microsoft explicitly rejected zero-based chunk 2 as
`message_too_large`; Core reported 2 of 4 chunks delivered, did not send chunk
3, and made no retry, DELETE, or cleanup write during a 592-second quiet window.
Teams UI showed the session-reset notice, ASCII begin/end markers, the permanent
queued receipt, and the accurate partial-delivery warning. The BMP and emoji end
markers were absent, as required after the rejected middle chunk.

This direct 413 closes the explicit-Rejected branch and confirms ordered
stop-on-Rejected behavior plus sanitized partial-delivery reporting. It does
not prove successful pure-BMP or pure-emoji near-limit delivery. Exact BMP and
supplementary-scalar accounting remains covered by deterministic automated
tests. Because the frozen contract explicitly accepts that the 80,000-byte
target may receive a 413 and directs maintainers to revisit headroom only after
direct 413 evidence, successful single-unit live boundaries are a focused
headroom follow-up rather than a new PR 9 blocker.

The frozen-contract Personal evidence now covers table fallback, mixed-Unicode
long fenced code, ordered overflow, intermediate ACK-loss `Unknown`, and an
explicit intermediate `Rejected`. GroupChat and channel remain `SKIPPED` until
suitable environments exist.

## Verification

Automated verification must cover:

- exact character, UTF-8-byte, UTF-16-byte, and unlimited measurements;
- BMP, CJK, supplementary emoji, combining marks, ZWJ sequences, and mixed text;
- every emitted chunk fitting its own budget, including synthetic code-fence
  close/reopen markers and language tags;
- newline/whitespace preference, order preservation, no truncation, valid UTF-8,
  and explicit unsplittable-budget failure;
- Teams Standalone hello and Unified parity advertising
  `utf16_bytes = 80_000`;
- new Core→old Gateway/no-hello 4,096-character fallback and decoding by a
  capability-aware old Core;
- table conversion before splitting, Teams native-table=false behavior, and the
  explicit `off` bypass;
- send-once, explicit reply, progressive overflow, and recovery chunk order;
- stop-on-first `Rejected` and stop-on-first `Unknown`, with no later chunk;
- delivered/total/failed-index partial-delivery classification;
- no warning, delete, retry, or fresh send after an unknown POST;
- HTTP 413 mapping to `message_too_large`; and
- no regressions in existing character-based Discord/Slack splitting or Teams
  progressive ambiguity tests.

Microsoft 365 Personal evidence verifies table fallback, mixed
ASCII/BMP/emoji long fenced-code presentation, ordered multi-chunk display,
intermediate overflow ACK-loss `Unknown`, and explicit
`message_too_large` rejection with no later chunk. Successful near-limit
pure-BMP and pure-emoji delivery is retained as a headroom follow-up because
the direct 413 is an accepted residual risk, not an unmet frozen acceptance
criterion. GroupChat and channel remain `SKIPPED` until environments exist.
Build, deployment, proxy injection, and every future live event each require
separate authorization.

> **Freeze note:** The proposal-language below is retained byte-for-byte. The
> metadata above records the accepted frozen state.

## Review Contract

This is the proposed PR-body contract. The PR description becomes canonical
only if a maintainer opens the PR and freezes this text under the repository's
review process.

### Goal

Replace Teams' temporary 4,096-character split with an exact conservative
UTF-16-byte budget, preserve Markdown/code-fence/table fallback behavior, and
make every required-ACK chunk sequence ordered, stop-on-failure, and explicitly
partial when only a prefix was delivered.

### Non-goals

Adaptive Cards, outbound authenticated mentions, Graph/RSC files, proactive
messaging, configurable Teams size limits, changing other platforms' advertised
limits, automatic POST retry, rollback of delivered chunks, and closing
GroupChat/channel live gates are not part of PR 9.

### Accepted Residual Risks

Microsoft's 100 KB limit is approximate, so the documented 80,000-byte target
may still receive an explicit 413 as the platform evolves. Teams Markdown
presentation differs across desktop, iOS, and Android. An operator can still
choose `tables = "off"` and receive raw pipes. A rejected later chunk can leave
a visible delivered prefix; rollback is intentionally avoided because it would
add ambiguous writes and could destroy successfully delivered content.

### Acceptance Criteria

All automated checks in this ADR pass; Standalone and Unified advertise the
same Teams budget; every generated chunk fits the negotiated unit; required-ACK
sequences stop at the first non-delivered outcome; unknown POST outcomes produce
no retry, cleanup, fresh send, or warning activity; partial-delivery counts are
sanitized and accurate; the 4,096 legacy fallback remains intact; and existing
Teams progressive and non-Teams character-splitting regressions pass.

### Follow-ups

Run the separately approved Microsoft 365 live matrix; revisit headroom only on
direct 413 evidence; add budget accounting if future activities carry mention
entities or cards; evaluate richer cross-client Markdown normalization; and
implement Adaptive Cards only after text-command semantics are stable.

## Consequences

### Positive

- Teams uses the platform's documented unit instead of a fictional character
  limit.
- ASCII and BMP-heavy long replies require fewer activities while emoji-heavy
  replies remain correctly bounded.
- Code fences and table fallbacks are budgeted after rendering.
- Users never receive a later suffix after a known missing middle chunk.
- Rolling upgrades remain safe without a protocol bump.

### Negative

- The generic splitter becomes more complex and must carry unit-aware tests.
- Larger individual activities may take longer to render or edit even though
  they remain within Microsoft's recommendation.
- Partial delivery cannot be made atomic with Bot Connector primitives.
- Cosmetic streaming previews remain more conservative than final messages.

## Alternatives rejected

1. **Keep 4,096 characters permanently.** Safe but knowingly misrepresents the
   platform, produces unnecessary activities, and leaves the UTF-16 capability
   unused.
2. **Advertise 100 KB.** Rejected because Microsoft labels it approximate and
   recommends an 80 KB implementation target.
3. **Use 80,000 Unicode scalars.** Rejected because supplementary characters
   consume twice the UTF-16 bytes of BMP characters.
4. **Use UTF-8 bytes.** Rejected because it is not the unit Microsoft documents
   for this limit.
5. **Split inside Gateway.** Rejected because Core owns final formatting,
   directive handling, ordered delivery health, and Unified/Standalone parity;
   Gateway-side splitting would hide per-chunk outcomes from Core.
6. **Continue after a rejected middle chunk.** Rejected because a suffix without
   its missing middle is a corrupt user view.
7. **Retry an unknown POST.** Rejected because it can duplicate an activity that
   Microsoft already committed.
8. **Use Adaptive Cards for every answer.** Rejected because cards have different
   formatting semantics, do not solve Markdown tables, and belong to a later
   explicitly reviewed feature.

## References

- [Microsoft: Format your agent messages](https://learn.microsoft.com/en-us/microsoftteams/platform/bots/how-to/format-your-bot-messages)
- [Microsoft: Update and delete messages sent from agent](https://learn.microsoft.com/en-us/microsoftteams/platform/bots/how-to/update-and-delete-bot-messages)
- [OpenAB platform schema: Teams](../platforms/schema/teams.toml)
