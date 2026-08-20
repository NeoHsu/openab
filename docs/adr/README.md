# Architecture Decision Record Index

This file routes maintainers and agents to the decision record that governs a
change. It is not a product specification, implementation-status ledger, or
release roadmap.

## How to use this index

1. Load the ADRs for the subsystem being changed before editing code or public
   configuration.
2. Treat an accepted ADR as decision authority and the current source and
   platform schema as authority for as-built behavior.
3. Record mutable Microsoft 365 acceptance state in the
   [Teams live-validation tracker](../msteams-live-validation.md), not in this
   index.
4. If implementation and an accepted ADR disagree, make the disagreement
   explicit and follow the repository's review-contract process before changing
   the decision.

## Project entry points

- Cron scheduler: [Basic Cronjob](basic-cronjob.md)
- Custom Gateway: [Custom Gateway](custom-gateway.md)
- LINE adapter: [LINE Adapter](line-adapter.md)
- Multi-platform adapters: [Multi-Platform Adapters](multi-platform-adapters.md)
- Microsoft Teams bot-only behavior: [Teams bot-only decisions](#teams-bot-only-decisions)

## Teams bot-only decisions

The existing Teams ADRs retain the historical stack labels below only to make
cross-ADR dependencies and old review records understandable:

- **M0 — delivery correctness:** authenticated ingress, bounded route and
  duplicate state, real write acknowledgement, and bot-owned mutations.
- **M1 — Graph-free daily UX:** typed scope, status, progressive content,
  attachments, formatting, and text commands.
- **M2 — proactive delivery:** trusted persistent routes and operator-owned
  cron delivery.

These labels do not define current support or release status. Read the linked
ADR for the decision and the
[Teams live-validation tracker](../msteams-live-validation.md) for mutable
Microsoft 365 evidence.

### Shared transport and delivery boundary

- [Gateway Capabilities and Delivery Semantics](gateway-capabilities-and-delivery-semantics.md)
  — capability negotiation, write outcomes, topology, and rolling compatibility.
- [Teams Ephemeral Ingress Route and Duplicate Suppression](teams-ephemeral-ingress-state.md)
  — authenticated process-local routes and duplicate publication state.
- [Teams Real Send Acknowledgement and Reply Correlation](teams-real-send-acknowledgement.md)
  — real Bot Framework activity IDs, send ACKs, and explicit reply correlation.
- [Teams Bot-Owned Message Mutations](teams-owned-message-mutations.md)
  — scoped ownership plus guarded update and delete.
- [Teams Public-Preview Message Reactions](teams-message-reactions-preview.md)
  — default-off Connector reaction support.

### Graph-free daily UX

- [Teams Typed Scope and Mention Routing](teams-typed-scope-and-mention-routing.md)
  — Personal, group-chat, and channel scope plus structured mention trust.
- [Teams Processing-Message Indicator](teams-processing-indicator.md)
  — default-off transient processing activity.
- [Teams Progressive Edit Response](teams-progressive-response.md)
  — default-off content placeholder and progressive update lifecycle.
- [Teams Metadata-First Attachment Ingress](teams-attachment-ingress.md)
  — trust-before-fetch attachment materialization without Graph.
- [Teams Budget-Aware Formatting and Ordered Long Messages](teams-formatting-and-long-messages.md)
  — UTF-16 budgeting, rendering, and ordered partial delivery.
- [Teams Text Command Parity](teams-text-command-parity.md)
  — authenticated ordinary-message command behavior.

### Proactive delivery

- [Teams Trusted Persistent Conversation Registry](teams-trusted-persistent-conversation-registry.md)
  — explicit, bounded, Gateway-local persistent route authority.
- [Teams Operator Cron over Trusted Persistent Conversations](teams-operator-cron-delivery.md)
  — operator-owned baseline schedules over exact active routes.

## Related operator documentation

- [Microsoft Teams setup (self-hosted)](../msteams-selfhosted.md)
- [Microsoft Teams enterprise deployment](../msteams-enterprise.md)
- [Microsoft Teams live-validation tracker](../msteams-live-validation.md)
- [Teams platform schema](../platforms/schema/teams.toml)
- [Configuration reference](../config-reference.md)
