# Repo map

## The loop

```
   ┌──────── Plan ────────┐ ┌─────── Design ───────┐ ┌──────── Build ────────┐ ┌──── Test ────┐ ┌──── Deploy ────┐
   │ /intent              │ │ /spec                │ │ /plan  (plan mode)    │ │ make verify  │ │ PR + AI review │
   │ intent.md            │→│ spec.md              │→│ plan.md → /build      │→│ verifier     │→│ @claude fixes  │
   │ GATE: PO accepts     │ │ GATE: build_decision │ │ GATE: plan approved   │ │ evals in CI  │ │ GATE: owners,  │
   └──────────────────────┘ └──────────────────────┘ └───────────────────────┘ └──────────────┘ │ release mgr    │
            ▲                                                                                   └───────┬────────┘
            │                       ┌──────────────── Maintain ────────────────┐                       │
            └── intent.md ──────────│ watch.py bands · Claude Security · Tag   │◄──── production ──────┘
                                    │ 1σ log · 2σ diagnose · 3σ PR/runbook     │
                                    └──────────────────────────────────────────┘
```

## What's where

```
CLAUDE.md                 under one page: commands + healthy output, conventions, never-do list
GLOSSARY.md               domain words: definition, example, counterexample, owner + invariants
CHANGELOG.md              what changed per version
.mcp.json                 MCP servers for agents (Playwright browser)
REVIEW.md                 AI + human review rules: passes, severity, nit cap, exclusions, tuning
AGENTS.md                 pointer for non-Claude agents
Makefile                  one command per check, all exit non-zero on failure

intent/NNNN-slug/         the work: intent.md → spec.md → plan.md (+ progress.md handoff)
templates/                intent, spec, plan, progress, adr, incident, eval templates (org standard)

.claude/
  settings.json           permissions (allow/ask/deny) + hook wiring
  hooks/                  protect-paths, guard-bash, guard-secrets, test-lock, production-gate, post-edit, verify-before-done, session-start
  skills/                 intent-writer, spec-writer, secure-api-review, compliance-gdpr, ux-ui-guidelines, incident-to-intent
  commands/               /intent /spec /plan /build /fix-bug /verify /review /pr-green /learn /incident /handoff /status
  agents/                 verifier, simplifier, researcher, adversarial-reviewer
  protected-paths.txt     frozen + generated paths (blocked for everyone at commit)
  guardrail-paths.txt     files agents may never edit (hooks, settings, CI, REVIEW.md, evals, checks)

.githooks/                pre-commit (protected paths, secrets, lint) · commit-msg (Work: trailer + plan drift)
.github/
  workflows/              ci · claude-review · evals · spec-from-intent · maintain · deploy
  CODEOWNERS              who approves what (policies → policy owners, .claude → tech lead, hooks → platform)
  pull_request_template.md  work item, plan adherence, literal verification evidence, gates

evals/                    agent-setup regression suite: *.json + run.sh + check.sh
maintain/                 watch.py (bands, Western Electric rules), bands.yaml, runbooks/, sample data, tests
managed-settings/         non-negotiable enterprise settings + jq production gate (platform team)

docs/
  PLAYBOOK.md             the playbook condensed, mapped to files here  ← start here
  TOOLS.md                everything an agent can use, and what it cannot do
  adr/                    architecture decision records
  ROLES.md                who does what, the six human gates
  GATES.md                every guardrail layer, autonomy per environment
  METRICS.md              leading/lagging metrics per stage
  SOURCE-OF-TRUTH.md      repo vs Jira/ServiceNow vs linked
  INTEGRATIONS.md         Claude Design, Code Review, Claude Security, Claude Tag, MCP, OTel
  policies/               security.md, compliance.md (GDPR, change mgmt): sources of truth for skills
  design/                 DESIGN-SYSTEM.md (tokens, components, voice), UX.md (WCAG 2.2 AA, UX rules)
  lessons/                post-mortems, read first in every investigation

src/ test/ scripts/       sample service + tooling (zero dependencies); test/hooks = guardrail tests
```

## How the pieces fit (one sentence each)

- **Artifacts** carry state between stages and people; frontmatter `status` + `build_decision` are the gate switches. `make status` reads them.
- **CLAUDE.md** is what every session knows on day one. Same mistake twice → `/learn` adds a line.
- **Skills** apply a policy the same way every time. They're advisory, so each one names its hard backstop.
- **Hooks** are the hard backstops: fast and per-file during build, approval-style only at deploy.
- **Commands** turn each stage into one repeatable prompt. Run by hand first, automate later (`spec-from-intent.yml` is that step for Design).
- **Subagents** keep scoped jobs out of the main context: verifier (fresh-eyes check, never fixes), researcher (reports, never edits), simplifier, adversarial-reviewer (confidence gate for headless loops).
- **Evals** test your agent setup like code. Change CLAUDE.md/skills/hooks → evals run → pass rate gates the merge.
- **REVIEW.md** makes AI review consistent and tunable; findings inform, code owners decide.
- **Maintain loop** is deterministic first: no tokens spent until a band breaks.

## Commands cheat sheet

| Command | Stage | Who |
|---|---|---|
| `/intent <idea>` | Plan | anyone |
| `/spec <id>` | Design | PO |
| `/plan <id>` (plan mode) | Build | engineer |
| `/build <id>` | Build/Test | engineer |
| `/fix-bug <bug>` | Test | engineer |
| `/verify <id>` | Test | engineer |
| `/review [pr]` | Deploy | anyone |
| `/pr-green <pr>` | Deploy | engineer |
| `/incident <signal>` | Maintain | on-call |
| `/learn <correction>` | any | anyone |
| `/handoff <id>` | any | engineer |
| `/status` | any | anyone |
| `make new name=x` · `make status` · `make metrics` · `make worktree name=x` · `make eval` · `make watch` · `make rollback env=staging` | | |
