# pi-core Plan: RMN Workflow Enablement (As of February 7, 2026)

## 1) Repository Role

`MediaMarrk/pi-core` is a public fork/mirror of `badlogic/pi-mono`.

Purpose:
- Maintain low-drift compatibility with upstream.
- Provide stable core capabilities consumed by `MediaMarrk/marrk-platform`.
- Keep fork-only changes minimal, generic, and upstreamable when possible.

Non-goals:
- No retail-media business logic.
- No account-specific campaign rules.
- No customer data, secrets, or proprietary operating playbooks.

## 2) Downstream Workflow Model (Reference)

`marrk-platform` is implementing these workflow IDs:
- `WF_DAILY_OPS_RUN`
- `WF_WEEKLY_PLAN`
- `WF_CAMPAIGN_BUILD`
- `WF_QA_PREFLIGHT`
- `WF_WEEKLY_REPORTING`
- `WF_QUERY_REVIEW`
- `WF_CHANGE_LOG`
- `WF_ASSET_TRACKING`
- `WF_LESSON_CAPTURE`

`pi-core` should supply generic runtime, model, UI, and automation primitives for these workflows without encoding retail-specific rules.

## 3) Package-to-Workflow Mapping

## 3.1 Package Capability Map

| pi-core package | Role for RMN workflows | Required stability focus |
|---|---|---|
| `@mariozechner/pi-ai` | Provider/model abstraction, tool calling, structured streaming events | Stable tool-call schemas, predictable usage/stop reasons |
| `@mariozechner/pi-agent-core` | Stateful orchestration, turn/event lifecycle, tool execution flow | Deterministic event order, resilient retries/abort semantics |
| `@mariozechner/pi-web-ui` | Mission Control UI primitives (chat/event panels/artifacts/attachments) | Extensible component APIs, predictable storage integration |
| `@mariozechner/pi-coding-agent` | Operator CLI workflows, diagnostics, scripted maintenance | Safe command/tool behavior and reproducible operation logs |
| `@mariozechner/pi-mom` | Async notifications/escalations in chat ops channels | Reliable message threading and artifact references |
| `@mariozechner/pi-tui` | Terminal fallback operations for low-bandwidth workflows | Stable rendering, keyboard handling, differential updates |
| `@mariozechner/pi-pods` | Optional self-hosted model runtime for cost/perf control | Operational reliability and model lifecycle consistency |

## 3.2 Workflow Support Matrix

| Workflow ID | Core dependencies expected from pi-core |
|---|---|
| `WF_DAILY_OPS_RUN` | `pi-agent-core`, `pi-ai`, `pi-web-ui`, optional `pi-mom` |
| `WF_WEEKLY_PLAN` | `pi-agent-core`, `pi-ai`, `pi-web-ui` |
| `WF_CAMPAIGN_BUILD` | `pi-agent-core`, `pi-web-ui`, optional `pi-coding-agent` |
| `WF_QA_PREFLIGHT` | `pi-agent-core`, `pi-web-ui` |
| `WF_WEEKLY_REPORTING` | `pi-agent-core`, `pi-ai`, `pi-web-ui` |
| `WF_QUERY_REVIEW` | `pi-agent-core`, `pi-ai`, `pi-web-ui` |
| `WF_CHANGE_LOG` | `pi-agent-core` event model + `pi-web-ui` audit surfaces |
| `WF_ASSET_TRACKING` | `pi-web-ui` task/document views + optional `pi-agent-core` automation |
| `WF_LESSON_CAPTURE` | `pi-web-ui` docs/workflow views + `pi-agent-core` task orchestration |

## 4) Core Workstreams in pi-core

## 4.1 Upstream Sync Reliability
Actions:
- Continue weekly `sync/upstream-YYYY-MM-DD` branches rebased on `upstream/main`.
- Keep `main` protection and required check context healthy.
- Keep sync PRs separate from feature/fix PRs.

Done when:
- Weekly sync cadence maintained.
- No recurring "Expected" status-check drift.

## 4.2 Orchestration/Event Contract Hardening
Actions:
- Validate `pi-agent-core` event coverage needed for workflow status transitions.
- Ensure tool execution lifecycle events remain stable for audit pipelines.
- Document event invariants consumed by Mission Control.

Done when:
- Downstream workflow state machines can map to stable event contracts.

## 4.3 UI Primitive Readiness
Actions:
- Verify `pi-web-ui` components support human-in-loop operations at scale:
  - queue/inbox views,
  - status transitions,
  - QA report and artifact rendering,
  - document/comment history context.
- Keep APIs generic and reusable across domains.

Done when:
- `marrk-platform` can build Mission Control without fork-local UI hacks.

## 4.4 Model/Provider Reliability
Actions:
- Keep `pi-ai` model/provider mappings and auth paths robust.
- Preserve typed tool-call behavior across providers used by downstream workflows.
- Maintain deterministic error surfaces for retry/escalation logic.

Done when:
- Workflow automations can switch providers without breaking contract expectations.

## 5) Governance Rules for Fork-only Changes

- Every fork patch must include a reason and downstream impact statement.
- Generic fixes should be submitted upstream.
- Temporary patches must include a de-fork target and owner.
- No domain vocabulary in core package behavior (keep it abstract/generic).

## 6) 30/60/90-Day Targets

## 30 days
- Maintain 4 consecutive weekly sync cycles.
- Publish and maintain fork-patch inventory.

## 60 days
- Upstream at least one reusable enhancement required by Mission Control workflows.
- Keep `marrk-platform` pinned to a known-good `pi-core` compatibility set.

## 90 days
- Keep fork drift near-zero.
- Establish predictable core release coordination cadence with `marrk-platform`.

## 7) Immediate Next Actions

1. Keep AGENTS + PLANS in sync with workflow evolution.
2. Create a versioned "core contract notes" artifact for:
   - workflow event expectations,
   - UI extension points,
   - provider/tool-call guarantees.
3. Start first Day-3 support cycle for `marrk-platform` implementation requests with minimal, generic changes only.
