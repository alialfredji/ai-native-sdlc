# ai-native-sdlc

A working starter repo for the [AI-Native SDLC Playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook), with a tiny Node service so every command actually runs.

- For teams who want to see how coding agents fit into plan, design, build, test, deploy and maintain.
- Every stage of the loop is a file in git. Every policy is a skill backed by a hook or CI check.
- Humans only spend attention at gates.
- The extended version (risk tiers, profiles, brownfield mode, multi-agent adapters, init CLI) is [ai-native-kit](https://github.com/alialfredji/ai-native-kit).

## Quick start

Needs: Node 20+, Python 3.8+, git, [Claude Code](https://docs.claude.com) (`npm i -g @anthropic-ai/claude-code`).

```bash
git clone https://github.com/alialfredji/ai-native-sdlc.git
cd ai-native-sdlc
make setup        # git hooks on, scripts executable
make verify       # build, lint, unit, integration, policy: all green
make status       # where every work item is in the loop
make watch        # maintain loop dry-run on sample metrics
claude            # start a session: hooks + skills + commands load automatically
                  # first run: accept the folder trust dialog and approve the playwright MCP server
```

## Try the loop

`intent/0001-health-version/` is a finished reference: read its intent, spec and plan, then `src/routes.mjs` and `test/unit/health.test.mjs`.
`intent/0002-self-service-order-cancel/` is your tutorial, sitting at Stage 1.
Walk it end to end with the [walkthrough](docs/WALKTHROUGH.md), then try to break the guardrails on purpose.

## Usage

| Command | Stage | Who |
|---|---|---|
| `/intent <idea>` | Plan | anyone |
| `/spec <id>` | Design | PO |
| `/plan <id>` (plan mode) | Build | engineer |
| `/build <id>` | Build/Test | engineer |
| `/verify <id>` | Test | engineer |
| `/review [pr]` | Deploy | anyone |
| `/incident <signal>` | Maintain | on-call |

Run `make help` to list every make target. The full cheat sheet is in the [repo map](docs/REPO-MAP.md#commands-cheat-sheet).

## How it works

- **Artifacts** (`intent.md`, `spec.md`, `plan.md`) carry state between stages. Frontmatter fields are the gate switches.
- **Skills** apply a policy the same way every time. **Hooks** are the hard backstops.
- **Evals** test the agent setup like code. The **maintain loop** spends no tokens until a metric leaves its band.

## Docs

- [Playbook](docs/PLAYBOOK.md): the playbook condensed, mapped to files here. Start here.
- [Walkthrough](docs/WALKTHROUGH.md): walk work item 0002 through every stage.
- [Repo map](docs/REPO-MAP.md): the loop diagram, what's where, how the pieces fit, all commands.
- [Adopting it](docs/ADOPTING.md): make it yours, adoption order, notes.
- [Roles](docs/ROLES.md), [Gates](docs/GATES.md), [Tools](docs/TOOLS.md), [Metrics](docs/METRICS.md), [Integrations](docs/INTEGRATIONS.md)
- [Changelog](CHANGELOG.md)
