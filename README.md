# scopework

One command that takes a codebase from cold repo to sequenced GitHub Issues — using Claude Code Agent Teams on subscription. No API keys.

```
scopework
┌──────────────────────────────────────────────────────────────────┐
│  Phase 0  Quick Wins*       trivial fixes applied before planning │
│  Phase 1  Reconnaissance*   4-9 analysts scan repo in parallel    │
│  Phase 2  Interview         branching design sessions, challenges │
│  Phase 3  Scope Validation  analysts suggest better approaches    │
│  Phase 4  Output            self-contained ROADMAP.md + Issues    │
└──────────────────────────────────────────────────────────────────┘
* skippable with --briefings or --execute-quick-wins
```

## What's new in v3

- **Cached briefings** — `scopework --briefings /tmp/plan-session-*/briefings/` reuses prior analyst output and skips the reconnaissance phase entirely.
- **Quick win execution** — `scopework --execute-quick-wins` applies trivial fixes (dead imports, missing types, lint issues) before the interview begins.
- **UX analyst** — Auto-spawned for repos with UI layers (React, Vue, Svelte, CSS frameworks). Evaluates component structure, accessibility, and design-system consistency.
- **Smarter interview** — The lead pauses for focused branching design sessions when you reveal something big. Analysts can challenge your approach with better strategies, not just confirm file lists.
- **Self-contained output** — ROADMAP.md doubles as the kickoff prompt. No separate kickoff doc needed — hand it to an agent and go.

## Install

```bash
git clone https://github.com/brianruggieri/scopework ~/tools/scopework
cd ~/tools/scopework
./install.sh
```

## Usage

```bash
cd ~/projects/your-repo
scopework
```

That's it. One command, one session, ~20-30 minutes.

## Options

```bash
scopework                              # full pipeline
scopework --briefings DIR              # reuse prior briefings, skip recon
scopework --execute-quick-wins         # apply trivial fixes before planning
scopework --dry-run                    # print launch prompt, don't run
scopework --no-issues                  # skip GitHub Issues, write PLAN.md
scopework --cleanup                    # restore CLAUDE.md, clean temp dirs
scopework --help                       # show usage
```

## What you get

- **ROADMAP.md** — prioritized phases with resolved decisions, usable as a kickoff prompt
- **GitHub Issues** — one per work item, with labels, milestones, and `Blocked by #N` dependency links
- **Resolved design decisions** — every choice surfaced by analysts gets answered during the interview
- **Co-created work items** — you see and confirm each item during the conversation, not after

## How it works

**Phase 0: Quick Wins** (optional, ~1-2 min) — When `--execute-quick-wins` is set, analysts' quick win findings (dead imports, missing types, trivial lint fixes) are applied automatically before planning begins. Keeps the interview focused on real decisions.

**Phase 1: Reconnaissance** (~2-5 min) — 4-9 analyst agents scan your codebase in parallel. Core analysts (architecture, quality, DX, tech debt) always run. Domain analysts (prompt engineering, API design, data pipelines, UX) spawn automatically when detected. Skipped entirely when `--briefings` provides cached output from a prior session.

**Phase 2: Interview** (~10-20 min) — The lead interviews you using real findings. Up to 15 questions across 5 phases: pain points, findings negotiation, design decisions, work item co-creation, and a reality check. When you reveal something big, the lead pauses for a focused branching design session — going deep on one topic before returning to the main thread. Mandatory follow-ups when answers are vague, contradictory, or introduce new topics.

**Phase 3: Scope Validation** (~2-3 min) — Analysts from Phase 1 resume (no cold start) and validate each work item's files, dependencies, and scope. Analysts can challenge your approach with better strategies — suggesting alternative files, different sequencing, or architectural changes — not just confirming what you proposed.

**Phase 4: Output** (~3-5 min) — Writes ROADMAP.md (which doubles as a self-contained kickoff prompt), then creates GitHub Issues via `gh` CLI. Each issue gets labels, a milestone, and dependency links. You confirm before issues are created. Falls back to PLAN.md if `gh` is unavailable.

## Requirements

- Claude Code CLI (subscription — Pro or Max plan)
- Agent Teams enabled: `settings.json` -> `"env": { "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1" }`
- Opus 4.6 model access
- Git repo as working directory
- `gh` CLI authenticated (optional — needed for GitHub Issues output)

## Testing tips

1. Start with `--dry-run` to review the launch prompt before committing to a session
2. Reuse briefings across iterations: `scopework --briefings /tmp/plan-session-*/briefings/`
3. Test against a repo you know well so you can evaluate interview and output quality
4. Watch session progress: `watch ls /tmp/plan-session-*/briefings/`
5. The interview is the product — judge quality by whether design sessions go deep and decisions get resolved

## Known limitations

- Agent Teams is experimental — session resumption and shutdown have known edge cases
- All agents run Opus 4.6 (no model mixing yet)
- The CLAUDE.md merge with existing project context can be noisy on large projects
- Very large repos (>100K LOC) may strain analyst context windows
- `gh` CLI must be authenticated for Issues output; use `--no-issues` as fallback

## License

MIT
