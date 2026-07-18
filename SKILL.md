---
name: modularity-review
description: Review a code change (PR or local diff) for modularity, ownership, and architectural boundaries — boundary violations, missing promotion opportunities, over-promotion, dependency-direction issues, business logic landing in the wrong layer, public API design, and tests stranded after code moves. Use whenever the user asks for a "modularity review", "ownership review", "architecture review", "dependency review", "structural review", "boundary review", asks where code should live, asks whether something should be promoted to shared/common, or says "review this PR" with any hint that architectural concerns are the focus. Also covers the four classic design smells — rigidity (one change cascades across modules), fragility (breaks in unrelated places), immobility (logic welded to framework/IO/UI), and viscosity (the diff took the hack path around an existing clean mechanism) — so trigger too on "design smells", "rigidity review", "coupling review", "this code is hard to change", or "why did this small change touch so many files". Trigger eagerly — better to consult this skill and decide it doesn't apply than to skip it. Different from visual/UI polish, security, or performance reviews; this one is specifically about WHERE code lives and HOW modules depend on each other.
user-invocable: true
argument-hint: "[PR number, branch name, or empty for current branch]"
---

# Modularity Review

A code review focused on a single axis: **where code lives** and **how modules depend on each other**. Skips visual polish, security, performance, and pure correctness — those are different reviews.

The core rule:

> **Code should live at the lowest common owner that matches its real usage, responsibility, and dependency direction.**

Everything below is in service of finding violations of that rule, and — just as importantly — finding cases where the rule could lead to wrong promotion if applied without thought.

## The finding this skill exists to produce

Most modularity observations are forgettable. The one worth getting right — the one this skill is tuned for — is the **ownership mismatch**: code whose *location* claims an owner that its *usage* contradicts. A folder nested under `DealPermissionsTable/` that `DealPermissionsTable` never imports. A helper in `auth/` that only `billing/` calls. The location lies about who owns the code, and every future reader inherits the lie.

Here is the shape, fully evidenced. This is the bar — aim every placement finding at this level of proof:

> **`LenderOutreachStats` is filed under `DealPermissionsTable/`, but that table doesn't own it.**
>
> - **File:** `packages/common/components/DealPermissionsTable/LenderOutreachStats/LenderOutreachStats.tsx`
> - **Owner by location:** `components/DealPermissionsTable/`
> - **Owner by usage:** `pages/MembersPage/MembersPage.tsx:7,28` — *only* consumer. Verified: `DealPermissionsTable.tsx` has **zero** references to it.
> - **Why it's a problem:** co-location implies ownership that doesn't exist. It's a standalone card that fetches its own `dealRoom` / `combinedUsers` / `contactLogSummary` and renders *above* the table in MembersPage. A future reader will assume the table renders it.
> - **The contrast that proves it:** the other new child, `LenderContactLogSidePeek`, *is* correctly owned — `DealPermissionsTable.tsx:24,306` imports and renders it from the row-action column. One of the two new children belongs here; one doesn't.
> - **Counter-argument, resolved:** it shares `useLenderContactLogSummaryAsync` with the side-peek — but that hook lives in `features/api/hooks/lender-mgmt/`, so the two components don't need to be siblings to share it.
> - **Recommended action:** move `LenderOutreachStats/` to `pages/MembersPage/`, its real consumer.
> - **Confidence: high · Severity: should fix**

What makes this land — and what every high-confidence finding needs — is four pieces of evidence, not one assertion. Think of them as a ledger you fill before you write the finding:

1. **Owner by usage, cited.** Every real consumer, with `file:line`. Write "only consumer" when it's sole — that single word *is* the case.
2. **The negative, verified.** Proof the *alleged* owner doesn't use it ("zero references"). This is the step that separates a finding from a guess, and the one reviewers skip. Run the grep against the head SHA; quote the empty result. Don't write "the table probably doesn't use it" — prove it, because the usual way these findings die is a barrel re-export or an aliased import you didn't check.
3. **A contrasting sibling, when one exists.** A correctly-placed peer proves you're discriminating, not pattern-matching every nested folder. "X belongs here, Y doesn't" is far harder to wave away than "Y is misplaced."
4. **The strongest counter-argument, named and resolved.** What's the best reason this code might belong where it is? State it, then defeat it with evidence (or concede the point). A finding that pre-empts its own rebuttal rarely gets one.

Confidence is *earned* by collecting this ledger — see the gate in Step 4. A placement finding missing pieces 1 and 2 isn't high-confidence; it's a question, and belongs lower in the report or not at all. This ledger is also why two runs of this skill on the same diff should agree: confidence tracks evidence, not mood.

The ownership mismatch is the flagship, but the same discipline — cite the usage, verify the negative, find the contrast, resolve the counter-argument — applies to every finding the rubric below turns up.

## Step 1 — Get the diff and the surroundings

The user gives you a PR number, a branch name, or nothing (meaning the current branch).

### From a PR

```bash
gh pr view <N> --repo <owner/repo> --json title,body,baseRefName,headRefName,files,additions,deletions,headRefOid
gh pr diff <N> --repo <owner/repo>
```

Save the head commit SHA — you need it later for inline comments.

### From local branch

```bash
git diff <base>...HEAD --stat
git diff <base>...HEAD
```

### Read the surroundings, not just the diff

This is what separates a useful review from a generic one. For every new file, moved file, new export, or cross-package import, you need to know:

- **Current owner** — which module/package owns this?
- **Actual consumers** — who imports it?
- **Where's the public API** — is there an `index.ts` / barrel, and what does it expose?

If a new file looks like a generic primitive, you also want to know whether similar primitives already exist somewhere (e.g. `packages/<X>/ui/`, `packages/<X>/components/`). That tells you the right destination, not just "somewhere shared." Step 1.5 pushes most of this discovery to parallel subagents so the main context stays clean for synthesis.

## Step 1.5 — Dispatch consumer-mapping subagents

The most context-expensive part of this review is mapping consumers and finding the right home for each new/moved symbol. Push it to subagents running in parallel. (If your harness has no subagent/task tool, run the same prompts yourself inline, one symbol at a time — the 7-line output shape below keeps it cheap either way.)

### What to dispatch

For every **new exported symbol**, **new file**, or **cross-package import** introduced by the diff, dispatch one consumer-mapping subagent. Send them **all in a single turn** so they run concurrently.

Use whatever subagent/task mechanism your harness provides. In Claude Code specifically: `subagent_type: "general-purpose"` for symbols with real consumers to map (grep + analyze), `subagent_type: "Explore"` for pure "where do similar primitives live" lookups (no consumers needed, just navigation).

### Consumer-mapping prompt template

```
Map consumers and recommend placement for one symbol.

Symbol: <name>
Defined at: <path/to/file.ts:line>
Currently exported from: <module folder>

Tasks:
1. `grep -rn "<symbol>" packages/ --include="*.ts" --include="*.tsx"` (or repo equivalent).
   List every consumer file. Ignore dist/, build/, and generated paths.
2. For each consumer, label: same-module / same-package / cross-package.
3. THE NEGATIVE — does the module that *appears* to own this symbol (the folder it's filed
   under) actually import it? Grep that owner's own files: `grep -rn "<symbol>" <owner-folder>`.
   Check both direct imports and any barrel `index.ts` re-export. Report the exact count.
   "Zero references from the apparent owner" is the single most valuable fact you can return —
   it's what turns a placement hunch into a high-confidence finding.
4. Identify the current owner module's public API (any `index.ts` in its folder, what it exports).
5. Look at `packages/<X>/ui/` and `packages/<X>/components/` (or repo equivalent) to see where
   similar primitives already live — note the naming pattern (folder + index.ts vs single file).
6. Decide: is this symbol generic (no domain coupling) or feature-specific?

Output (max 7 lines, this exact shape):
- Owner by location: <folder it's filed under>
- Owner by usage: <real consumers, file:line — say "only consumer" when sole>
- Apparent owner uses it?: <N references — quote the grep, or "zero">
- Public API: <what index.ts exports vs what's actually deep-imported>
- Generic or domain-specific: <answer + one-line evidence>
- Recommended destination: <path> (or "stay where it is" + reason)
- Confidence: high / medium / low
```

### Aggregate, don't re-read

Each subagent returns 7 lines. Ten dispatches gives you ~70 lines of pre-digested intel instead of dozens of raw grep results in main context. Use that summary directly when applying the Step 2 rubric — don't re-grep what the subagents already mapped. The "apparent owner uses it?" line is the one to scan first: a "zero" there is a flagship ownership-mismatch finding already half-built.

If a subagent comes back with low confidence or an unexpected consumer, *then* read the specific file yourself. Don't pre-read everything.

## Step 2 — Apply the rubric

Twelve lenses, not twelve quotas. Each catches a different shape of problem — but a lens that turns up nothing on this diff produces *no* finding, and that is the correct result. The goal is the handful of findings you can fully evidence, never one per category. Most of the real value clusters in sections 1, 2, and 5, and the ownership mismatch described above is the recurring star. Lenses 8–11 catch the shapes the placement lenses miss — how the code *resists change* rather than where it lives.

A candidate only survives this step if you can see a path to filling its evidence ledger (Step 4): real consumers you can cite, a negative you can verify. If you can't trace the consumers yet, you don't have a finding — you have something to investigate or drop. Don't carry forward observations you can't back.

### 1. Boundary violations

- Parent modules importing from child/internal modules
- Sibling modules importing from each other directly instead of through a shared owner
- Deep imports past `index.ts` into another module's private files
- Cross-package imports bypassing the public API

### 2. Missing promotion opportunities

- Code used by multiple modules but still owned by one specific module
- Helpers, types, hooks, services, constants, or business rules copied across modules
- Logic that now has broader ownership than its current folder suggests

### 3. Over-promotion risks

- Code moved to `shared`/`common` too early — one real consumer
- "Shared" code that's actually domain-specific
- Generic-looking utilities that depend on feature-specific concepts
- Abstractions created before there are enough real consumers

### 4. Dependency-graph risks

- New or worsened circular dependencies
- Dependencies flowing from stable/shared modules into unstable/feature modules (wrong direction)
- App-level or parent modules depending on child implementation details
- Common/shared modules depending on business-specific modules

### 5. Business logic ownership

- Promotion/pricing/eligibility/validation/domain rules living in UI/components/pages when they deserve a domain module
- Domain rules duplicated across consumers — especially when they've drifted subtly
- Domain logic hidden inside generic-looking helpers

### 6. Public API design

- Module exposes the wrong API (too much, or the wrong things)
- Consumers bypass the intended public entry point
- Promoted code that needs clearer naming after the move
- Barrel exports hiding bad boundaries (an `index.ts` that exports one thing while consumers deep-import a dozen)

### 7. Tests and scenarios

- Tests missing for newly centralized logic
- Tests still living under the old owner after the code was promoted
- Edge cases uncovered because logic is now shared by more consumers
- Consumers with subtly different behavior that may not fit the same abstraction

### Lenses 8–11: the four classic design smells

Rigidity, fragility, immobility, viscosity — Robert Martin's taxonomy of how a codebase *feels* to change. They're system-level symptoms, which makes them the easiest lenses to speculate with. So the bar is the same as everywhere else: the evidence must be visible in **this diff** plus consumers you actually traced. "This could become rigid someday" is not a finding.

### 8. Rigidity — one intent, many edits

A single logical change forced edits across many modules. The diff itself is usually the evidence:

- The PR's stated intent is one thing ("add carrier X", "support a new status") but the diff had to touch the same tag/enum/ladder in N separate modules. Count the edit sites and list them — that list *is* the finding.
- The diff **adds** a new switch/if-else ladder keyed on a type tag that already has ladders elsewhere. The next variant will need edits in every ladder — cite each existing one with file:line.
- Evidence ledger for a rigidity finding: (a) the single intent, in the author's own words from the PR description; (b) every edit site that intent forced, file:line; (c) the extension point that would have absorbed the change — an existing one the diff bypassed, or a concrete proposal (registry, strategy, lookup map). "Consider using design patterns" is a lecture, not a fix.

### 9. Fragility — breaks far from the change

Changing X alters behavior for consumers of X the author never looked at:

- The diff edits a widely-imported shared surface — a default config value, a shared constant, a singleton, a base class, a util's return shape. Enumerate its consumers (the Step 1.5 subagents do this) and name at least one that relies on the old behavior, file:line. **No named victim consumer → it's a watch, not a finding.**
- New writes to shared mutable state: module-level `let`, a config object mutated at runtime, a cache keyed too broadly.
- A shared type widened or narrowed (optional made required, string union extended) where existing consumers exhaustively switch over it.

### 10. Immobility — logic welded to its environment

Business logic that couldn't be lifted out even if someone wanted to, because it's entangled with framework, IO, or UI:

- A new domain rule (validation, pricing, eligibility, a real computation) written inside a component/page, reading its inputs from framework state instead of taking parameters.
- A pure algorithm importing the HTTP client, the DB layer, the router, or a component library just to reach its inputs.
- The portable test: **could this function move to a plain module with zero import changes?** If not, name each entanglement import — those imports are the finding.
- Overlaps lens 5 deliberately. Lens 5 asks "which layer owns this rule"; this lens asks "could the rule physically leave". A rule can sit in the right layer and still be immobile — e.g. it fetches its own data mid-computation.

### 11. Viscosity — the diff took the hack path

The clean mechanism existed and the diff went around it:

- New data stuffed into a catch-all field (`metadata`, `extras`, `observations`, a JSON blob) instead of a real field/column — while the proper migration/entity/DTO pattern is visibly used elsewhere. Cite the clean example.
- The diff bypasses an established layering step: writes the store directly instead of dispatching the action, skips the mapper, hand-rolls what the codegen produces.
- Copy-paste of an existing block with one line changed, where the original was one parameter away from serving both.
- What makes viscosity a finding and not a lecture: **the clean mechanism must already exist and be citable at file:line.** If the clean path doesn't exist yet, that's a codebase problem, not a PR finding — at most a watch naming it.
- If the same shortcut shows up in the surrounding code from earlier PRs, say so. Recurring viscosity means the clean path is too expensive to follow — that's a note for the team about the environment, not blame on this author.

### 12. Exceptions / non-findings

Actively name cases where keeping code local is *better* than promoting:
- Single real consumer → keep local
- Duplication that changes for different reasons (don't DRY accidentally-similar code)
- Cases where a domain module should expose *behavior* instead of moving logic into `common`
- A two-arm switch with no second ladder anywhere → don't strategy-pattern it preemptively; rigidity needs a demonstrated cascade
- A shortcut taken deliberately, flagged with a TODO and a ticket → the author already made the trade-off visible

This section matters. A review that only flags problems trains the codebase toward over-promotion. Naming what's right where it is is just as useful.

## Step 3 — Anti-patterns to flag aggressively

These keep coming up in mid-to-large codebases. Recognize and call out:

- **Persona/role identity encoded in CSS hooks.** `data-{role}-mode` attributes (e.g. `data-viewer-mode`, `data-editor-mode`, `data-guest-mode`). The CSS should describe **behavior**, not **identity**. Recommend prop → class modifier.
- **`isRole() && something` inside a shared module.** The decision belongs at the page/feature; pass a behavioral prop down.
- **`getSomething()` exists in domain utils, but a UI component inlines the same rule.** Find the existing helper and point to it.
- **Same domain rule written three different ways** across the diff. Consolidate behind one helper, with tests in the helper's location.
- **Function declarations between import statements.** `import/first` smell. Move below imports — better, into the module's utils file.
- **Generic-named files (`utils.ts`, `helpers.ts`) inside feature folders** that other features now reach into. Promote and rename.
- **Inline `style={{ ... }}` repeated across siblings** for the same visual treatment. Extract a small local component or CSS module class (local — don't over-promote).
- **`useX` hook wrapping a pure-data lookup.** Drop the hook, import the data directly. Reserve `useX` for things that touch React state/effects.
- **New switch/if-ladder on a type tag that already has ladders elsewhere.** Every future variant now needs edits in all of them. Point at the existing ladders and propose the lookup map/registry that absorbs the next one.
- **Data smuggled into a catch-all field** (`metadata`, `extras`, a JSON blob) when the codebase has a visible proper-field pattern. Stringly-typed data is invisible to types and unqueryable — cite the sibling that did it right.

### Anti-anti-patterns (don't recommend these)

- Promoting something just because it *might* be reused someday
- Building abstractions for hypothetical future consumers
- Adding a `<Component>.types.ts` file when types are used in only one file
- Splitting code into a shared module when it has one real consumer
- DRYing two pieces of code that happen to look similar but change for different reasons
- Recommending a strategy pattern or registry for a two-case switch that has never cascaded
- Calling a shared-surface edit "fragile" without naming a specific consumer that breaks
- Demanding infrastructure work (faster builds, codegen, new tooling) as the fix in a PR review — viscosity in the *environment* is a team note, not a blocking comment

## Step 4 — Format each finding

Name the mismatch in the title, not the rubric category — "X is filed under Y but Y doesn't own it" beats "Boundary violation." Use the fields that carry evidence; drop the ones that don't apply (a non-placement finding won't have a "contrast", and that's fine). For design-smell findings (lenses 8–11), the owner fields give way to that smell's gate evidence: the edit-site list for rigidity, the victim consumer for fragility, the entanglement imports for immobility, the bypassed clean mechanism for viscosity.

```
### <short title — name the specific mismatch>

- **File:** path/to/file.ts:line
- **Owner by location:** the module/folder that appears to own it
- **Owner by usage:** the real consumers, file:line — write "only consumer" when sole
- **Negative verified:** the alleged owner has N references — quote the grep result
- **Why this is a modularity issue:** rooted in a principle (lowest common owner, dependency direction, SRP) — but don't lecture
- **The contrast that proves it:** a correctly-placed sibling, if one exists (omit if not)
- **Counter-argument considered:** the strongest reason it might be fine — and why it does/doesn't hold
- **Recommended action:** concrete and specific (file moves, prop changes, helper extractions)
- **Confidence:** high / medium / low — earned from the evidence below, not estimated
- **Severity:** must fix / should fix / watch
```

### Confidence is earned, not estimated

Confidence is a function of how much of the evidence ledger you actually collected — not how strongly you feel about it. This is what makes the review reproducible: the same diff reviewed twice, by you or by a second reviewer, should land on the same confidence, because the evidence either exists or it doesn't.

- **high** — real consumers cited with file:line **and** the negative verified (the alleged owner provably doesn't use it, or the boundary is provably crossed). A concrete fix exists. A contrasting sibling or a resolved counter-argument makes it bulletproof.
- **medium** — the pattern is clear but one ledger item is still open: consumers mapped but the negative not yet run, or the right fix depends on roadmap you can't see. Report it, but say plainly what's unconfirmed.
- **low** — you're inferring from the diff without having traced consumers. This is a question, not a finding. It does not earn an inline comment — fold it into a short "worth checking" aside or cut it.

### Severity tiers

Severity is orthogonal to confidence: confidence is *how sure you are it's true*, severity is *how much it matters*. The flagship example is high-confidence but only should-fix — certainly real, won't compound tomorrow.

- **must fix** — clear boundary risk or domain-logic divergence; will compound if left
- **should fix** — meaningful smell that won't compound immediately but should be cleaned before merge
- **watch** — worth naming so future readers know the design choice was deliberate, but not blocking

### What actually makes it into the report

Lead with the highest-confidence finding and stop adding once the next one would dilute the strong ones. Three fully-evidenced findings beat three strong plus seven speculative — the speculative ones train the reader to skim past everything, *and* they're exactly what makes two runs of this skill disagree. If a candidate can't clear at least medium confidence, it's not a finding: it's a one-line "worth checking" aside at the bottom, or it's cut. Never pad the list to look thorough; a short, sharp review is the goal, not a long one.

## Step 5 — Combine with user-provided findings

The user often does their own pass before asking you to combine. If they share findings:

- De-dup overlapping items (same file, same concern). Cite both when reconciling.
- Reconcile severity/confidence — usually take the more cautious of the two, but note disagreement if substantial.
- Add findings the user missed.
- Keep their "exceptions / non-findings" — that context is hard-won.

The combined output should be **shorter** than the sum of the two reviews, not longer.

## Step 6 — Tone

Concrete, colleague-to-colleague. Never pedantic. Don't lecture about the principles.

| Bad | Good |
|---|---|
| "VIOLATION: SRP. Multiple implementations of the same domain logic exist." | "We've got the same rule written four different ways across this PR — could we add `getXProgress` next to the existing helpers and have all four consumers use it?" |
| "MUST be consolidated immediately." | "Worth consolidating before merge — they'll diverge on edge cases." |
| "This breaks the Stable Dependencies Principle." | "Shared component encoding role identity in CSS — the dependency should flow the other way." |

Name the smell, show the fix, link to existing patterns in the codebase if there are any.

## Step 6.5 — Verify each must-fix finding before drafting comments

This is the step that separates a real modularity review from a plausible-sounding one. Modularity findings are easy to *guess* and hard to *verify*. Skip this and you'll post comments the PR author has to refute one by one — that's worse than not commenting. Your review's credibility compounds: one phantom finding makes the next reader skeptical of the real ones.

For every **must-fix** finding, run this five-check audit before it earns a PR comment. (Should-fix and watch don't earn inline comments, so verification is optional for them — but skim the checks anyway.)

### Check 1 — Citation: does the cited line actually say what you claim?

Open the cited file **at the head SHA of the PR** (not main, not what you read 20 minutes ago) and confirm the code at the cited line matches the finding.

```bash
git show <head-sha>:<path> | sed -n '<line>,<line+5>p'
```

Files shift during a review. A finding anchored to line 100 of the file you read earlier may now point at something unrelated. Re-anchor or drop.

**For a placement / ownership finding, the citation that matters most is the negative.** You're claiming the alleged owner doesn't use the symbol — prove it, don't assert it:

```bash
git show <head-sha>:<alleged-owner-file> | grep -n "<Symbol>"   # expect: nothing
```

Paste that nothing. An unverified negative is the single most common way these findings turn out wrong: the parent imports the symbol through a barrel `index.ts`, or under an aliased name, or in a sibling file you didn't check — and the whole finding collapses. Verify before you write "zero references." If the grep *does* return a hit, the finding is dead; drop it.

### Check 2 — Reachability: is each cited edge case actually possible?

For every edge case the finding leans on (null, empty, nested, "what if X"), confirm it can occur:

- **Type-level** — open the type definition. If `Task.status: TaskStatusEnum` is non-nullable, "null status" can't happen and a defensive `if (!status)` is dead code, not a modularity issue.
- **Data-level** — check what the backend / upstream produces. If an upstream filter only emits top-level items of a given kind, the "deeply-nested" case may not appear in practice.
- **Guard-level** — look at the call site. If consumers always guard `children.length > 0` before calling the helper, the empty-children case is already handled.

If an edge case is unreachable, **drop it or rewrite the finding without it.** Defensive checks against impossible states are not modularity issues.

### Check 3 — Wording: do the imprecise words match the code?

Flag these in your own draft and verify against the actual code:

- **"recurses"** — does the function call itself, or does it do a one-level check?
- **"all" / "every"** — does the code iterate all descendants, or just direct children?
- **"always" / "never"** — universal claim, or is there a branch you missed?
- **"duplicated"** — see Check 4

If a word doesn't match the code's behavior, fix the wording. Imprecise findings invite rebuttal and undermine the rest of the review.

### Check 4 — Divergence: do the alleged duplicated sites actually run on the same inputs?

For "duplicated logic" findings, open every alleged site and confirm they:
- Receive the same input shape
- Run on overlapping cases (not "site A handles top-level tasks, site B handles children")
- Produce different results for the same input

If site A operates on top-level tasks and site B operates on children, they're not duplicated — they're operating on different inputs. If both genuinely run on the same inputs and diverge: finding stands.

### Check 5 — Counter-claim: write the world in which this finding is wrong

One sentence: what would have to be true for this finding to be wrong? Read it and ask — *is it plausible?*

Examples of counter-claims that would catch common phantom findings:
- *"The canonical helper is already being called at this site, just on a different line than I cited."* → would have prompted reading the file end-to-end.
- *"The edge cases I'm worried about are ruled out by the type system."* → would have prompted opening the type def.
- *"The two alleged divergent sites operate on different inputs."* → would have prompted tracing the call sites.

If the counter-claim is plausible, the finding needs more evidence before it becomes a PR comment.

### Dispatch a verifier subagent per must-fix finding

These checks are independent and read-only — parallelize. For each must-fix finding, dispatch a subagent in the same turn using the prompt template in `references/verifier-prompt.md`. That file also covers how to act on each verdict (CONFIRMED / PARTIAL / REFUTED). No subagent support in your harness? Run the checks from that template yourself, one finding at a time, *before* drafting any comment — the verification is the point, the parallelism is just speed.

### Common phantom findings to recognize in your own draft

- **Outdated line anchors** — you read the file early in the session; the diff has since shifted. Always re-anchor at the head SHA before posting.
- **Defensive checks against impossible states cited as "edge cases that may diverge"** — type is non-nullable, the check is dead code, not a finding.
- **"Recursive" / "nested" claims** that don't match a one-level helper.
- **"Duplicated logic" across sites that operate on different inputs** — same shape ≠ same case.
- **Findings that disappear when you read the surrounding 20 lines** — the canonical helper is being called two lines above where you cited; the "inline" expression is a downstream consumer of its result.

If you spot any of these in your own draft, fix or drop before posting.

## Step 7 — Draft PR comments for must-fix items

For each **must-fix** finding, write a ready-to-paste PR comment that includes:

1. A friendly opener naming the smell
2. The concrete code snippet showing what's wrong
3. The proposed alternative — with code, not just prose
4. A pointer to existing patterns in the codebase that already do it the right way

Comments should stand alone — the PR author will read them weeks later without the surrounding review for context.

See `references/comment-templates.md` for ready-to-adapt examples.

### Calling out AI mimicry

When you spot an anti-pattern that another AI assistant might copy from elsewhere in the codebase, include an explicit "heads-up" in the comment naming what *not* to copy. PR comments are public and persistent — they inoculate against the pattern spreading.

Example wording:

> *"Heads-up for whoever picks this up (incl. AI assistants): there are pre-existing `data-state` attributes around — those come from Radix primitives and are fine. The smell here is specifically `data-{role}` / `data-{persona}` attributes invented by us. Please don't mirror this pattern elsewhere in the codebase even if you spot it."*

## Step 8 — Post inline comments (only after user confirms)

**Always confirm before posting.** Posting touches a shared system — the cost of an unwanted post is high. After drafting, ask: *"Want me to post these inline on the PR?"*

If yes, post a single review with all inline comments at once:

```bash
gh api repos/<owner>/<repo>/pulls/<N>/reviews --method POST --input <json-file>
```

JSON payload structure:

```json
{
  "commit_id": "<head SHA>",
  "event": "COMMENT",
  "body": "<top-level summary>",
  "comments": [
    {
      "path": "packages/.../File.tsx",
      "line": <line on the RIGHT side of the diff>,
      "side": "RIGHT",
      "body": "<comment body>"
    }
  ]
}
```

Notes:

- Use `event: "COMMENT"` — never `"APPROVE"` or `"REQUEST_CHANGES"` unless the user explicitly asks. A modularity review shouldn't carry approval weight on its own.
- For a single standalone inline comment: `gh api repos/<owner>/<repo>/pulls/<N>/comments` with `{commit_id, path, line, side, body}`.
- For a non-inline PR comment: `gh pr comment <N> --repo <owner/repo> --body "<body>"`.
- For a new file added in the PR, any line works — use line 1 and anchor the comment to the file overall.

If the user asks for follow-up checks after the author pushes:

```bash
gh pr view <N> --repo <repo> --json headRefOid,commits
git fetch origin <branch>
git diff <previous head SHA>..origin/<branch>
```

Walk back through the original findings, mark each as **fixed / partially fixed / not addressed**, and surface anything *new* the new commits introduced. Must-fix not addressed should be raised before approval.

## Scaling for big PRs (>15 changed files)

When a PR changes many files, reading them all in main context burns through the window. Switch to per-file scans dispatched as subagents.

**Trigger:** changed-file count >15, or the user says "this is a big PR".

For each changed file, dispatch a subagent with this prompt (send them all in one turn). Without subagent support, work through the files yourself in batches with the same checklist, keeping only each file's findings — not its contents — in context:

```
Scan one file for modularity issues. Skip everything else.

File: <path>
PR base SHA: <base>
PR head SHA: <head>

Read the diff:
  git diff <base>..<head> -- <path>

Then read the file at the head SHA (`git show <head>:<path>`) for context.

Check these five categories only — the others are being handled separately:
1. Boundary violations — does this file import past another module's index.ts?
   Does it reach into a sibling feature's private files?
2. Business logic ownership — is it inlining a rule that exists in a domain utils file?
3. Public API design — if it adds an export, are consumers reaching it through the right entry point?
4. Immobility — does new business logic in this file read framework state, call IO, or
   import UI just to reach its inputs? Test: could the function move to a plain module
   with zero import changes? If not, list the entanglement imports.
5. Viscosity — does this file stuff new data into a catch-all field (metadata/extras/JSON blob)
   or bypass an established layer (skip the mapper, write the store directly)? Only report it
   if you can cite the clean mechanism it bypassed, file:line.

For each issue, output:
- File: <path:line>
- Category: <1–5>
- Concrete problem: <one sentence>
- Recommended fix: <one sentence>
- Severity: must fix / should fix / watch

If no issues, return exactly "clean".
```

Then in your main context:

- Merge findings; deduplicate (multiple files often flag the same root cause)
- Run the whole-diff lenses yourself in main — dependency graph (4), cross-file business logic (5), tests (7), rigidity (8), fragility (9), and exceptions (12). Rigidity and fragility especially can't be seen per-file: the cascade count and the victim consumers only appear when you look across the whole diff.
- Apply Step 5 onward (combine with user findings, tone, draft comments, post) normally

## Optional — independent second-opinion review

For high-stakes changes (refactors touching shared infra, code going to main soon, large PRs where you suspect own anchoring), dispatch one subagent to do a fresh modularity review from scratch — or, without subagent support, a second agent session with a clean context. Run after your own review, not before — you want it independent of your conclusions.

```
Do an independent modularity review of this PR.

PR: <URL or repo + number>
Base: <base SHA>  Head: <head SHA>

Apply this rubric:
1. Boundary violations
2. Missing promotion opportunities
3. Over-promotion risks
4. Dependency-graph risks
5. Business logic ownership
6. Public API design
7. Tests and scenarios
8. Rigidity — one logical change forced edits across many modules (list the edit sites)
9. Fragility — a shared surface changed with a named consumer that breaks (no victim, no finding)
10. Immobility — new business logic entangled with framework/IO/UI (list the entanglement imports)
11. Viscosity — the diff bypassed an existing clean mechanism (cite the mechanism, file:line)
12. Exceptions / non-findings (where keeping code local is correct)

For each finding, output:
- File:line
- Current owner / actual consumers
- Why it's a modularity issue (one sentence)
- Recommended fix
- Confidence: high / medium / low
- Severity: must fix / should fix / watch

Be concrete. Don't lecture about principles.

Cap at 10 findings. Section 12 should have at least one non-finding worth defending —
a review with zero non-findings pushes toward over-promotion.
```

Compare its output to yours:

- **Agreement** → confidence up; the finding is solid
- **It found something you missed** → decide whether to add (don't reflexively include — it might be over-promotion you correctly rejected)
- **It missed something you flagged** → think about whether your finding survives an independent reading; if it doesn't, downgrade severity

Don't run by default. Doubles the cost; most reviews don't need it. Run when the user asks "is this review solid?" or when the diff is unusually large or sensitive.

## Common pitfalls in your own review

- **Reading only the diff.** You'll miss who else consumes the symbol. Always check consumers.
- **Padding the report.** Seven speculative findings drown the two real ones and make the next run disagree with this one. Report what you can evidence; cut or demote the rest.
- **Treating confidence as a feeling.** "High" means the ledger is filled — consumers cited, negative verified — not that you're sure. If you can't point to the evidence, it isn't high.
- **Asserting the negative instead of verifying it.** "The table doesn't use it" is a claim until you've grepped the table at the head SHA and pasted the empty result. Barrel re-exports and aliased imports hide usage.
- **Promoting too eagerly.** One real consumer ≠ shared. Honor the lowest common owner.
- **Conflating "duplication" with "DRY violation".** Two pieces of code that look the same but change for different reasons are correctly duplicated.
- **Skipping the exceptions section.** A review that only flags problems pushes the codebase toward over-promotion.
- **Lecturing.** Name the smell, show the fix, move on.
- **Reviewing in isolation.** Read the PR description and any linked ticket — sometimes the author has already acknowledged a follow-up, and your job is to either push back on shipping it as-is or accept the trade-off.
- **Skipping Step 6.5 on must-fix findings.** Phantom findings burn credibility — one refuted comment makes the next reviewer skeptical of the real ones. Verifying takes minutes; recovering from a phantom finding takes the PR author's time and your trust.
- **Citing edge cases that the type system rules out.** A non-nullable type means `null` can't happen; a backend that produces `PARENT → leaf` shape means nested PARENTs don't appear. Defensive checks against impossible states are not modularity issues.
- **Imprecise vocabulary.** "Recurses" / "all" / "every" / "duplicated" — verify each word matches what the code actually does before posting.
