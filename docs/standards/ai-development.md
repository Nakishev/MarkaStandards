# AI/LLM in Development

AI/LLM-assisted work is part of Marka’s standard development and operational model. Teams use AI in two complementary ways that work side by side:

- **AI-assisted engineering across roles:** Developers, QA engineers, DevOps engineers, and SREs use interactive AI tools, repository skills, and the Marka Agents operator console for implementation, code review, test design, backlog refinement, infrastructure and deployment work, and incident triage.
- **Marka’s software factory:** For well-scoped backlog items, teams can opt into Marka Agents’ automated work-item-to-PR pipeline (planner, sandboxed worker, and reviewer) running on Azure Container App Jobs.

The software factory does not replace the operator console or human-led AI-assisted engineering. Teams choose the workflow that matches the task’s clarity, risk, and scope while keeping customer data protection and human merge authority explicit.

Provider usage depends on the project type:

- **Commercial/customer projects:** Use only approved enterprise-grade or isolated deployments. Allowed options are self-hosted/private deployments of Azure OpenAI (Microsoft Foundry), Enterprise subscriptions from Anthropic, or Enterprise subscriptions from OpenAI. Do not send customer code, customer data, secrets, production telemetry, or sensitive business context to personal, free, trial, or unapproved AI accounts.
- **Internal projects:** No provider restrictions apply by default. Any model or provider may be used if it fits the task, cost, and data sensitivity. Never expose secrets, and document project-specific exceptions where needed.

AI capabilities belong inside operational workflows alongside daily developer, QA, DevOps, and SRE assistance. **Marka Agents**, deployed at https://agents.marka-development.com (source: `marka-agents`), provides both the **operator console** for interactive, human-driven workflows and the **Azure DevOps software factory** for automated planning, sandboxed implementation, pull request review, and scheduled telemetry triage.

## Marka Agents Platform

Use the **Marka Agents operator console** as the shared operational entry point for AI-assisted development, QA, DevOps, and SRE workflows. The console provides shared navigation for **Agent Runs**, **Review Runs**, **Work Item Runs**, **App Insights**, **Pull Requests**, **Work Items**, **Plans**, **Settings**, and **System Health**. Engineers use it to trigger on-demand PR reviews, work item checks, and App Insights triage, preview AI output before publishing, configure safety gates and per-agent models, and monitor automated software-factory runs.

Each run in the console makes the following information visible:

- Project, repository, workspace, work item, or pull request being analyzed
- Run status, run type (`Manual`, `Scheduled`, `Workflow`), run source (`UI`, `CLI`, `Schedule`, `PullRequestHook`, `WorkItemHook`, `Chain`), start time, duration, publication status, and minimum severity
- Summary of the analysis in plain language
- Findings grouped by severity, category, and related code or work item context
- Links back to Azure DevOps or the relevant operational system
- Clear suggested actions for the assignee, reviewer, QA/SRE engineer, or project lead

The **Agent Runs** landing page unifies runs across all five agents in one table: PR reviewer, work item advisor, App Insights analyzer, planner, and coding worker. Tenant admins see all runs for their tenant; non-admin users see only runs they own and cannot view shared App Insights runs.

Under the hood, Marka Agents also runs three automated software-factory roles (**planner**, **worker**, and **reviewer**) alongside the interactive **work item advisor**, **App Insights analyzer**, and an optional internal **Teams assistant**. Azure DevOps boards and pull requests remain the source of business state and human decisions; roles hand off through Azure DevOps artifacts and PostgreSQL state rather than calling each other directly.

### Core Platform Rules

- **Agent proposes, trusted code applies.** Models never hold Azure DevOps credentials, database credentials, or publishing tokens, and never write directly to Azure DevOps. Deterministic application code validates each typed model result, checks safety gates, and performs all external writes.
- **Board agent principal (`marka.agent@marka-software.company`).** Teams trigger automated planning by assigning a Product Backlog Item or Bug to the configured agent principal (`PlanEvents__AgentPrincipalName`, internally `marka.agent@marka-software.company`). This identity is only a board assignee (Stakeholder access is enough): it never signs in and holds no personal access token. The application registration’s service principal performs all Azure DevOps API writes.
- **Repository instructions drive agent behavior.** Both the planner and the PR reviewer automatically load the repository’s root `AGENTS.md` (the reviewer reads it from the PR’s merge-base commit, up to 64 KB, so a pull request cannot alter the rules it is reviewed against).
- **Per-agent model selection.** Tenant admins configure the model deployment and reasoning effort (`low`, `medium`, `high`, `xhigh`) per agent under **Settings → Models** (PR reviewer, planner, work item advisor, App Insights analyzer, and coding worker). Each run reads its saved choice at admission or falls back to the deployment default (using Entra auth by default, with no automatic model fallback mid-run).

## Container App Jobs Architecture

All scheduled, event-driven, and worker workloads run as **Azure Container App Jobs** owned by Terraform (`marka-agents/infra/terraform/`). The API Container App and web console serve operators, while the jobs talk directly to PostgreSQL, Azure DevOps, Log Analytics, and Azure OpenAI. Scaling the API to zero does not interrupt automated workflows.

Trusted jobs share one .NET console image (`Marka.Agents.Scheduler`, selected by CLI mode); the coding sandbox runs a separate digest-pinned toolchain image (`Dockerfile.sandbox`) in its own resource group and Container Apps environment.

| Job | Trigger | Mode / Image | Responsibility |
| --- | --- | --- | --- |
| `caj-marka-agents-scheduler` | Schedule (`0 6 * * *`, daily 06:00 UTC) | Default (`Marka.Agents.Scheduler`) | Daily App Insights telemetry triage |
| `caj-marka-agents-reviewer` | Event (KEDA Service Bus `pr-review-events`, 1 msg/exec) | `review-events` (`Marka.Agents.Scheduler`) | Automatic PR reviews and worker-chain final-commit reviews |
| `caj-marka-agents-planner` | Event (KEDA Service Bus `work-item-plan-events`, 1 msg/exec) | `plan-events` (`Marka.Agents.Scheduler`) | Automatic PBI/Bug planning when assigned to `marka.agent@marka-software.company` |
| `caj-marka-agents-dispatcher` | Schedule (`*/2 * * * *`, every 2 minutes) | `worker-dispatch` (`Marka.Agents.Scheduler`) | Advances PostgreSQL worker chains, starts/resumes controller jobs, marks PRs ready, enqueues final review |
| `caj-marka-agents-worker-manual` | Manual (started by dispatcher or `mise run worker`) | `worker-manual` (`Marka.Agents.Scheduler`) | Trusted worker controller: stages repo snapshot, supervises sandbox, archives outputs, validates commits, publishes branch and PR |
| `caj-marka-agents-worker-sandbox` | Manual (started once per worker run by controller) | `Dockerfile.sandbox` (digest-pinned, `4 vCPU / 8 GiB`) | Isolated coding sandbox in its own environment (`cae-marka-agents-worker-sandbox`) with `AcrPull` and coding-model key only |

### Storage and Isolation Boundaries

- **PostgreSQL (system of record):** Owns runs, immutable request/policy snapshots, exclusive execution claims, checkpoints, branch contributions, and `worker_chains` rows. One project reservation prevents concurrent worker runs against the same project.
- **Azure Files (untrusted staging handoff):** Mounted read/write into the sandbox at `/handoff` for `in/request.json`, `in/base.bundle`, `out/result.json`, `out/output.bundle`, and logs. Treated as untrusted; generated code can touch staging, so staging never replaces archived evidence.
- **Private Azure Blob storage (trusted artifact archive):** Accessed only by the controller’s managed identity (shared-key access disabled, 30-day lifecycle). Stores original inputs before sandbox launch and collected outputs after the sandbox stops, verified with SHA-256 manifests (`worker-artifacts/v1`).
- **Sandbox credential boundary:** The sandbox runs in a separate Container Apps environment so full sandbox egress does not share a network with the API or trusted jobs. Its dedicated managed identity holds only `AcrPull` and Key Vault secret read on a dedicated coding-model key. It never receives Azure DevOps tokens, Entra client secrets, database connections, Langfuse keys, or archive-write access.

## End-to-End Agentic Delivery Flow (Work Item to PR Review)

As an opt-in capability alongside the operator console and human-led AI-assisted engineering, assigning a well-scoped Product Backlog Item or Bug to `marka.agent@marka-software.company` runs a database-driven, one-pass flow from backlog item to one reviewed pull request with no human step in between. A human still owns the final review and merge decision.

Use this flow for well-defined, bounded code changes in repositories with clear `AGENTS.md` rules and automated build/unit-test checks. Keep ambiguous requirements, architectural decisions, UI/UX design, infrastructure/Terraform/CI pipeline edits (which the worker blocks by policy), exploratory QA, and DevOps/SRE operations with AI-assisted engineers and the operator console.

```
Work item assigned to marka.agent@marka-software.company
  → Service Hook (workitem.updated) → Service Bus (work-item-plan-events)
  → caj-marka-agents-planner (creates child Tasks + worker_chains row)
  → caj-marka-agents-dispatcher (every 2 min, in dependency order)
      → caj-marka-agents-worker-manual (trusted controller)
          → caj-marka-agents-worker-sandbox (isolated coding + build/test)
          ← validated Git bundle → pushes feature/agents/#<id>/<slug> + Draft PR
  → caj-marka-agents-dispatcher (all Tasks qualified → marks PR Ready → sends WorkerPullRequestReady)
  → Service Bus (pr-review-events) → caj-marka-agents-reviewer (one review + summary verdict)
  → Human reviewer verifies CI, approves, and merges
```

### 1. Intake and Automatic Planning (`caj-marka-agents-planner`)

1. A team member assigns a Product Backlog Item or Bug to `marka.agent@marka-software.company`.
2. An Azure DevOps `workitem.updated` (`System.AssignedTo`) service hook publishes the event to the `work-item-plan-events` Service Bus queue, starting one `caj-marka-agents-planner` execution.
3. Trusted code verifies tenant, organization, project opt-in (**Settings → Work Items → Automatic planning**), item type, and claims the run for that assignment revision.
4. The planner reads the work item, comments, existing child tasks, linked items, and the repository’s default branch (starting with root `AGENTS.md`) through read-only tools (capped at 24 tool calls, 300 seconds, and 200,000 tokens).
5. **Additive writes only:** Trusted code creates worker-sized child Tasks in dependency order (tagged `marka-plan`, Backlog Priority set to plan order, up to 8 tasks, assigned to `marka.agent@marka-software.company` unless the project turns auto-assignment off to review plans first), posts one plan comment (`Plan <runId>`), and moves the parent to the configured state (default `Committed`). The planner never overwrites parent title/description/acceptance criteria and never edits or deletes existing tasks.
6. **Clarification return:** If the item lacks enough detail to split safely, the planner posts its questions in a comment and reassigns the item back to the person who assigned it (or the configured fallback assignee).
7. **Chain start:** When `PlanEvents__DispatchWorker` is enabled (`worker_dispatch_create_chains`), all planned Tasks were created and assigned to the agent, and the plan matches the worker’s trusted tenant/owner/project/repository scope, the planner inserts one `worker_chains` row in the same database save that completes the plan run.

### 2. Chain Dispatch (`caj-marka-agents-dispatcher`)

- Runs every 2 minutes under a PostgreSQL advisory lock so only one tick acts at a time.
- Drives each chain’s planned Tasks sequentially in dependency order, starting `caj-marka-agents-worker-manual` with a bound run UUID and resuming interrupted runs automatically (up to bounded launch/resume limits).
- Never runs a model itself; posts visible status notices on the parent work item for stops and completions, and on a Task when a run ends `Blocked`.
- Operational levers in Terraform: `worker_dispatch_create_chains` stops new chains from being created; `worker_dispatch_paused` pauses new Task starts while letting recovery, PR readiness, review delivery, and notices finish.
- **Manual operator runs:** Operators can also start, resume, or explicitly rerun one Task with `mise run worker -- <Task ID>`, `mise run worker -- resume <runUUID>`, or `mise run worker -- rerun <originalUUID>` (at most one rerun per Task; no automatic model retries).

### 3. Sandboxed Implementation and Trusted Publication (`worker-manual` + `worker-sandbox`)

1. **Admission and staging:** The controller verifies Task eligibility, scope, freshness, and project reservation, captures an exact base commit, stages `in/request.json` and `in/base.bundle` to Azure Files, archives the input snapshot to private Blob storage, and starts one `caj-marka-agents-worker-sandbox` execution.
2. **Coding and local validation:** Inside the sandbox, the coding harness works in a disposable worktree, runs the repository’s required build and unit-test commands, commits locally, and writes `out/result.json`, `out/output.bundle`, and logs.
3. **Validation and policy checks:** After observing the sandbox stopped, the controller archives outputs with SHA-256 digests, scans for known credential literals, and rejects any result that violates schema, usage caps, or clean-Git rules:
   - Exact base ancestry, no merge commits, no symlinks, no submodules
   - Forbidden paths blocked (infrastructure, Terraform, `.github`, and recognized CI pipeline files)
   - Required commit author `Marka Agent <marka.agent@marka-software.company>` with a Conventional Commits subject naming the grouping item and `Task #<taskId>` in the body (no other `Co-authored-by` identities)
   - Size and budget caps: ≤ 400 non-generated added + deleted lines, ≤ 12 commits, ≤ 1 MiB changed bytes, ≤ 1,800 s sandbox time, < 400,000 observed tokens
4. **Trusted publication:** In a fresh Git environment with hooks and credential helpers disabled (never running returned tests while holding credentials), the publisher pushes validated commits to one shared agent branch per grouping item (`feature/agents/#<groupingId>/<slug>`, targeting the configured integration branch, typically `develop`), creates or updates one **draft** pull request, links the grouping item and contributing Tasks, and posts a Task comment.
5. **Strict boundaries:** The worker never reassigns Tasks to people, never marks Tasks Done, never edits parent fields or state, never merges, and never enables autocomplete. Sandbox validation output is treated as self-reported evidence; CI pipelines and human review remain mandatory before merge.

### 4. PR Readiness, Single Automated Review, and Human Merge

1. When every Task in the chain reaches a qualifying outcome (`Published`, `DryRun`, or `NoChanges`) and the final published commit is the branch head, the dispatcher marks the draft PR ready and sends one internal `WorkerPullRequestReady` message to `pr-review-events`. (Chain-created draft PRs are ignored on initial creation so the reviewer runs once on the finished branch, not after every Task.)
2. `caj-marka-agents-reviewer` reviews that exact final commit, posts eligible inline threads, and ends with one **review summary** comment containing the verdict (`Looks good`, `Changes suggested`, or `Blocking issues`), finding counts by severity, and the reviewed commit.
3. **One pass only:** Nothing loops back to the worker after review. If someone pushes new commits after readiness, the chain stops as `stale-review` instead of re-triggering.
4. **Human ownership:** A human reviewer inspects the PR, confirms CI and model-supplied details, approves or requests changes, and merges according to [Workflow — Code Review and Pull Requests](workflow.md#code-review-and-pull-requests). Tasks move to Done only when a human completes the PR or updates them manually.

## Work Item Review Workflow (Advisor)

Use the **Work Item Advisor** in the Marka Agents operator console to improve backlog quality before grooming, planning, or implementation and to detect unclear or incomplete issues. Developers, QA engineers, and product owners can run it on demand for bugs, features, tasks, and technical debt items—independently of automatic planning—to check whether a work item contains enough information to act safely:

- Reproduction steps for bugs, including the specific screen, dialog, endpoint, or workflow affected
- Expected behavior and actual behavior
- Environment and context such as project, user role, browser, feature flags, deployment slot, or tenant
- Acceptance criteria or a testable target state
- Related commits, builds, pull requests, incidents, dependencies, or previous work items
- Attachments, screenshots, logs, or telemetry links when they clarify the issue

When the analysis identifies missing information, mark the item as needing clarification rather than ready for implementation. Update the item in Azure DevOps and re-run the check. Published findings are backlog-hygiene feedback, not a replacement for product ownership.

## Pull Request Review Workflow

Use the pull request review workflow as an additional quality gate before merge. Reviews start either manually from the console, automatically via an Azure DevOps `git.pullrequest.created` service hook (draft PRs skipped) when **Automatic review** is enabled for the repository, or from a completed worker chain.

Each review pins one PR snapshot (iteration, source commit, merge-base commit, and diffs) and loads root `AGENTS.md` from the merge-base commit. Two engines are supported: `SingleCall` (one model request with the diff) and `Agent` (read-only tool loop that inspects changed files, diffs, and directories of the snapshot).

The review evaluates:

- Correctness risks introduced by the diff
- Regression risks in business logic, persistence, concurrency, configuration, infrastructure, or integrations
- Missing or weak tests for changed behavior
- Unsafe handling of secrets, telemetry, customer data, or production configuration
- Dependency or container changes that may affect deployment or runtime behavior
- Whether linked work items and PR descriptions explain intent, validation, and rollout concerns

Every posting review ends with one summary comment (verdict, counts by severity, reviewed commit). Inline comments carry hidden finding-ID markers so retries never duplicate posted threads. Blocking findings require requested changes or follow-up commits before merge; human reviewers remain responsible for the final merge decision.

## App Insights Monitoring Workflow

Use the App Insights workflow for telemetry triage against configured Log Analytics workspaces. It runs manually from the console (restricted to `TenantAdmin`) and automatically once per day at 06:00 UTC via `caj-marka-agents-scheduler`.

The workflow runs a baseline KQL pack (severe traces, exceptions, failed requests, dependency failures), continues partial runs if at least one query succeeds, and analyzes compact evidence for:

- Exceptions, failed requests, dependency failures, and abnormal status-code patterns
- Spikes or regressions in error rate, response time, dependency duration, or availability
- Repeated incidents connected to the same service, endpoint, tenant, customer scenario, or deployment
- Missing or low-quality telemetry that prevents root-cause analysis
- Correlation between incidents, recent releases, pull requests, work items, or infrastructure changes

Runs persist compact incident evidence and query statuses only (never full raw telemetry result sets). Approved incidents publish as Azure DevOps Bugs with dedupe-key protection against duplicates and independent publishing safety gates.

## Teams Assistant (Internal)

Marka Agents includes an optional internal **Marka Agent** personal Microsoft Teams bot for single-turn AI chat and permission-scoped Staff Management lookups, own-time booking, monthly time analytics, and absence reads. It uses a separate single-tenant Bot app registration and delegated caller authentication; it never uses `marka.agent@marka-software.company`, holds no cross-turn memory, and does not start software-factory runs.

## Publishing, Safety Gates, Tracing, and Follow-up

- **Independent write gates:** PR reviews, Work Items/Planner, Worker publication, and App Insights Bug publishing each have independent `ReadOnlyMode` and `DryRun` safety gates (plus per-repository PR overrides). When gated, analysis still runs and saves previews without writing to Azure DevOps.
- **Idempotent markers and receipts:** Posted PR threads carry hidden finding-ID markers; work item comments carry visible first-line markers (`Plan <runId>`, `Marka worker <runId>`, `Marka chain notice ...`) because Azure DevOps strips hidden HTML markers from work item comments. Every write records a durable receipt so retries skip already-published artifacts.
- **Metadata-only agent tracing (Langfuse):** The API and Container App Jobs can export one OpenTelemetry trace per agent run to Langfuse carrying metadata only (agent name, `run_id`, model, token counts, latency, and tool names). Prompts, responses, and tool argument contents are never exported.
- **Data protection on published output:** For commercial/customer projects, ensure published AI-generated text does not expose secrets, personal data, customer-confidential context, or internal-only infrastructure details beyond the intended audience.

Teams should treat Marka Agents output as an auditable operational signal:

- Review critical and high-severity findings before merge or release.
- Track unresolved work item clarification findings during backlog grooming.
- Convert recurring App Insights findings into engineering tasks or observability improvements.
- Document accepted risks or false positives in the linked work item or pull request.
- Re-run analysis after material changes when the original finding affected merge or release readiness.

When adding new AI/LLM automation to a project, document the provider, model family, data categories sent to the model, retention assumptions, approval scope, and fallback behavior in the project README or ADRs.

## Agent Instruction Files and Skills

Interactive AI coding and engineering agents (Claude Code, Codex, Cursor, Copilot, PI) are part of the daily workflow for developers, QA engineers, DevOps engineers, and SREs—used directly on human-owned tasks and alongside Marka’s software factory. Every repository gives them the same instructions a new team member would get:

- `AGENTS.md` at the repository root is the canonical instruction file: repository shape, documentation map, task runner usage, conventions, plan lifecycle, validation expectations, and secrets policy. Marka Agents’ planner and PR reviewer also read this file automatically, so keeping it accurate directly improves automated plans and reviews. Nested `AGENTS.md` files may add directory-scoped rules (e.g. `webapp/AGENTS.md`).
- `CLAUDE.md` is a thin adapter that imports `AGENTS.md` (`@AGENTS.md`); do not duplicate content. The same applies to `.cursor/rules`, `.github/copilot-instructions.md`, and similar harness files: pointer, not copy.
- Project skills live in `.agents/skills/<name>/SKILL.md` (with `evals.json` where the skill has a testable outcome) and are symlinked into `.claude/skills/`. Skills encode repository-specific procedures (design-system checks, IDE tooling, deploy runbooks), not general knowledge.
- Hooks (e.g. `.claude/hooks/post-edit-check.sh` running `tsc --noEmit` after edits) are acceptable when they are fast and deterministic.
- Plans an agent produces go to `docs/exec-plans/active/` and follow the lifecycle in [Workflow — Planning and Execution Plans](workflow.md#planning-and-execution-plans).
- Interactive coding agents never commit, push, deploy, or change secrets on their own; the developer reviews the diff and runs `mise run verify` before any of those. The only autonomous commit/push exception is Marka Agents’ worker publishing validated commits through trusted code to its scoped `feature/agents/#<groupingId>/<slug>` branch, where CI and human merge approval remain mandatory.
- Do not commit agent memory or session state (`.brv/`, `.claude/settings.local.json`, tool caches); gitignore them. Generic MCP-tool boilerplate that does not describe the repository does not belong in `AGENTS.md` or `copilot-instructions.md`.
- Agent identities that appear as commit authors ("Cursor Agent", "T3 Code") are acceptable in small projects; in team projects the developer is the author and the agent is mentioned in the body (`Co-authored-by:`), except for Marka Agents worker commits, which use `Marka Agent <marka.agent@marka-software.company>` with `Task #<taskId>` in the body.

---
