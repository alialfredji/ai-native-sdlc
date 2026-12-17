# Adopting it in your project

## Make it yours

1. **Swap the sample service** for your code. Keep the Makefile target names; change their bodies (`make test` → `pnpm test`, `cdk synth`, etc.) and update the healthy-output table in CLAUDE.md.
2. **Re-run `/init`** in Claude Code and merge the useful parts into CLAUDE.md. Trim to one page.
3. **Policies**: replace `docs/policies/*` and `docs/design/*` with your org's real sources; have each owner sign off; regenerate the matching skill.
4. **Protected paths**: edit `.claude/protected-paths.txt`.
5. **GitHub**: add secret `ANTHROPIC_API_KEY`; branch protection on `main` with required CODEOWNERS review and the `ci` check; environments `staging` and `production` (required reviewers = release managers); replace `@your-org/*` in CODEOWNERS; optional repo variable `GATE_ON_IMPORTANT=true`.
6. **Evals**: replace the 4 seeds with 20-50 real recent tasks.
7. **Metrics source**: replace `maintain/data/*.csv` with a fetch from your monitoring.
8. **Regulated?** Hand `managed-settings/` to platform/compliance.

## Adoption order (don't skip ahead)

1. **Week 1-2**: CLAUDE.md + `make verify` + intent/spec/plan by hand. Measure time intent → spec.
2. **Week 3-4**: hooks + REVIEW.md + AI review on PRs. Tune nits.
3. **Month 2**: evals in CI, worktrees/parallel sessions (2-3 max), `/fix-bug` discipline.
4. **Month 3+**: `spec-from-intent` automation, maintain loop, auto mode for small-blast-radius work, managed settings.

Each stage's gates must exist before automation accelerates through them.

## Notes

- Hooks are Node scripts (no jq dependency); `managed-settings/production-gate.sh` keeps the playbook's jq version.
- `git commit` touching `src/` or `test/` needs `Work: NNNN` (or `Work: chore`). Regenerated files: `make gen` then `ALLOW_GENERATED=1 git commit`.
- Managed-settings keys evolve; verify against the current Claude Code settings reference before rollout.
- Evals and workflows call the Claude API and cost money; start with `workflow_dispatch` only if needed.

## Version notes

> **v0.2** closes the agent-trust gaps: agents can't edit their own guardrails, can't fake "done",
> CI never mixes PR code with secrets, tools are wired (`.mcp.json`), and handoffs, glossary and ADRs
> give agents memory across sessions. See [CHANGELOG.md](../CHANGELOG.md).
> The extended version (risk tiers, profiles, brownfield mode, multi-agent adapters, init CLI) lives in
> the sibling repo **ai-native-kit**.
