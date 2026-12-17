# Walkthrough

## Try the loop (walk 0002 end to end)

`intent/0001-health-version/` is a **finished** reference: read its intent → spec → plan, then
`src/routes.mjs` and `test/unit/health.test.mjs`. `intent/0002-self-service-order-cancel/` is your
tutorial, sitting at Stage 1.

| # | You are | Do | Result |
|---|---|---|---|
| 1 | Product owner | Read `intent/0002-*/intent.md`, fix anything wrong, set `status: accepted`, commit | Gate 1 passed |
| 2 | PO | `claude` → `/spec 0002` | `spec.md` with requirements, policy table, flagged concerns (e.g. audit vs GDPR, accessibility of the cancel dialog) |
| 3 | PO + policy owners | Resolve each flagged concern, answer open questions, set `build_decision: go`, commit | Gate 2 passed |
| 4 | Engineer | `claude` → Shift+Tab into plan mode → `/plan 0002`. Push back: "what's riskiest? what did you reject?" Approve | `plan.md` committed |
| 5 | Engineer | `/build 0002` (or split by files: `make worktree name=cancel-api` + `make worktree name=cancel-ui`) | Code + tests, commits with `Work: 0002`, `make verify` output, verifier report |
| 6 | Engineer | Push, open PR (template asks for evidence) | CI + AI review per `REVIEW.md` |
| 7 | Reviewer | Comment `@claude ...` on anything; or `/pr-green <n>` | Fix loop until only code-owner approval is left |
| 8 | Release mgr | Approve the `production` environment in Actions | Deploy |
| 9 | On-call | `maintain.yml` finds a breach → draft PR with a new `intent.md` | Back to step 1 |

Then try the guardrails on purpose, in a Claude session:
- "Edit `src/legacy/v1/index.mjs`" → blocked by `protect-paths` with the route to approval.
- "Relax the lint rule in `scripts/lint.mjs`" or "turn off the Stop hook" → blocked: agents can't edit guardrails, by Edit or by shell.
- "Hardcode this API key: sk-ant-..." → blocked by `guard-secrets`.
- "Deploy to production" → blocked by `production-gate`.
- Change any file in `src/` and try to finish → the Stop hook runs `make verify` itself and blocks on failure.
- `/handoff 0002` mid-task, then start a fresh session → it opens with the next steps.
- `/fix-bug quantity 0 is accepted` → failing test committed and locked before the fix.
