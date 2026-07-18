# modularity-review

An [Agent Skills](https://agentskills.io)-format skill — built for [Claude Code](https://claude.com/claude-code), works with any compatible agent (Codex CLI, Cursor, Gemini CLI, Copilot, …) — that runs an architecture-focused review on a pull request or local diff. It looks at one axis only: **where code lives** and **how modules depend on each other** — boundary violations, missing promotion opportunities, over-promotion, dependency direction, business logic landing in the wrong layer, public API design, and tests stranded after code moves. It also checks the four classic design smells — rigidity, fragility, immobility, and viscosity — translated into evidence you can point at in a diff. Pure Markdown, no dependencies beyond `git` and the `gh` CLI.

The core rule it enforces:

> Code should live at the lowest common owner that matches its real usage, responsibility, and dependency direction.

## When to use it

- Reviewing a PR where architectural concerns are in scope.
- Deciding where a new helper, hook, component, or type should live.
- Deciding whether something should be promoted to a shared/common module — or whether it would be premature.
- Auditing recent refactors for boundary violations or stranded tests.
- Anytime you'd say "modularity review", "ownership review", "architecture review", or "boundary review".

It's deliberately *not* a substitute for a general code review — see "What it deliberately doesn't do" below.

## How it works

1. Pulls the diff and reads the surroundings — current owner, actual consumers, public API of each touched module.
2. Dispatches parallel subagents to map consumers and find the right home for each new or moved symbol.
3. Runs a 12-section rubric — boundary violations, missing promotions, over-promotion risk, dependency direction, business-logic ownership, public API design, tests, the four design smells (rigidity, fragility, immobility, viscosity), and an explicit "exceptions / non-findings" pass that argues for keeping code local.
4. For big diffs (>15 files), fans out per-file scans as subagents to keep main context clean.
5. Verifies every must-fix finding with an independent subagent before it earns a PR comment (citation, reachability, wording, divergence, counter-claim).
6. Drafts ready-to-paste inline comments, then asks before posting.

The verification step is the part most modularity reviews skip. It exists because phantom findings burn the reviewer's credibility for the rest of the PR.

## Install

The skill follows the open [Agent Skills](https://agentskills.io) format (`SKILL.md` + `references/`), so it works with any compatible tool — Claude Code, Codex CLI, Cursor, Gemini CLI, Copilot, and others. Pick whichever of these fits your setup:

**Via the skills CLI** (works across tools, easiest):

```bash
npx skills add evasconcelos/modularity-review
```

**Commit it into a project** for the whole team: copy the repo contents into `.agents/skills/modularity-review/` (the cross-tool convention) or `.claude/skills/modularity-review/` (Claude Code).

**Drop the folder in directly.** Download or copy the repo contents into `~/.claude/skills/modularity-review/` (or your tool's skills directory) — that's it.

**Clone straight into the skills directory.**

```bash
git clone https://github.com/evasconcelos/modularity-review.git ~/.claude/skills/modularity-review
```

**Clone elsewhere and symlink** (handy if you want the repo under your usual `~/dev/` tree):

```bash
git clone https://github.com/evasconcelos/modularity-review.git ~/dev/modularity-review
ln -s ~/dev/modularity-review ~/.claude/skills/modularity-review
```

To update later, `git pull` inside the repo.

## Use

Inside Claude Code:

```
/modularity-review               # review the current branch vs. main
/modularity-review 1234          # review GitHub PR #1234
/modularity-review feature-x     # review a specific branch
```

Claude will also trigger the skill automatically when you ask for a "modularity review", "ownership review", "architecture review", "boundary review", or when reviewing a PR with architectural concerns in scope. Other tools invoke it by name per their own convention (e.g. `$modularity-review` in Codex CLI, or just asking for a modularity review).

The skill parallelizes consumer-mapping and finding-verification via subagents where the harness supports them (Claude Code's task tool); on tools without subagents it degrades gracefully — the same prompts run inline, sequentially.

## What's in the repo

```
SKILL.md                          # the skill definition Claude Code loads
references/
  comment-templates.md            # ready-to-adapt PR comments for the 10 most common findings
  verifier-prompt.md              # prompt for the must-fix verification subagent
```

`SKILL.md` is the entry point. `references/` is loaded on demand: `comment-templates.md` when drafting inline comments, `verifier-prompt.md` when dispatching verification subagents for must-fix findings.

## What it deliberately doesn't do

This skill stays in its lane. It won't:

- Review visual polish, layout, accessibility, or design-system drift — use one of the design-focused skills.
- Run a security review — use `/security-review` or equivalent.
- Look at performance, bundle size, or rendering hot paths.
- Check correctness or pure logic bugs that don't have a modularity dimension.
- Approve or request changes on a PR. It posts inline comments with `event: COMMENT` only; the human still makes the call.

The narrowness is the point. A review that tries to cover everything ends up covering nothing well.

## Philosophy

A few things the skill leans on hard:

- **The ownership mismatch is the flagship.** The finding worth getting right is code whose *location* claims an owner its *usage* contradicts — a folder under `Foo/` that `Foo` never imports. Everything is tuned to produce that finding, fully evidenced, every time.
- **Confidence is earned, not estimated.** A finding is "high confidence" only when its evidence ledger is filled: real consumers cited with `file:line`, *and* the negative verified (proof the alleged owner doesn't use it), with a contrasting sibling and a resolved counter-argument where they exist. Same diff, same evidence, same verdict — that's what keeps two runs from disagreeing.
- **Verify the negative.** "The parent doesn't use it" is a claim until you grep the parent at the head SHA and paste the empty result. Barrel re-exports and aliased imports are where unverified negatives go to die.
- **Read the surroundings, not just the diff.** A new file's home depends on who imports it, not what it looks like.
- **Signal over volume.** Three fully-evidenced findings beat three strong plus seven speculative. The marginal ones train the reader to skim and make re-runs diverge, so they get cut or demoted to a one-line aside.
- **Design smells need diff-visible evidence.** Rigidity, fragility, immobility, and viscosity are system-level symptoms, which makes them easy to speculate with. Each gets a hard gate: rigidity needs the actual list of edit sites one intent forced, fragility needs a named victim consumer, immobility needs the specific entanglement imports, viscosity needs the existing clean mechanism cited at `file:line`. "This could become rigid someday" is not a finding.
- **Name what's right, not just what's wrong.** A review that only flags problems pushes the codebase toward over-promotion. The "exceptions / non-findings" section is required.
- **Concrete, colleague-to-colleague tone.** Name the smell, show the fix, link to existing patterns in the codebase. Don't lecture about principles.

## License

MIT — see [LICENSE](./LICENSE).
