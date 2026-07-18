# Verifier Subagent Prompt

Use this prompt to dispatch a subagent that verifies one must-fix finding. Dispatch one per finding; send them all in the same turn so they run in parallel. If your harness has no subagent/task tool, run the checks below yourself, one finding at a time — sequential verification is fine; skipped verification is not.

```
Verify one modularity-review finding before it becomes a PR comment.

Finding (verbatim):
<paste the full finding here>

PR head SHA: <sha>
Repo path: <path on disk>

Run these seven checks in order:

1. CITATION — Open the cited file at the head SHA (`git show <sha>:<path>`). Confirm the
   code at the cited line matches what the finding claims. If the file shifted, find the
   actual line; if the code is gone, the finding is stale.

2. NEGATIVE (placement / ownership findings) — The finding claims the alleged owner doesn't
   use the symbol. Verify it: `git show <sha>:<alleged-owner-file> | grep -n "<Symbol>"`
   should return nothing. Then sanity-check the two usual escape hatches: is the symbol
   re-exported through a barrel `index.ts` the owner imports? Is it imported under an alias?
   If any of these surfaces a real use, the finding is REFUTED — the owner does consume it.
   (Skip this check for non-placement findings.)

3. REACHABILITY — For each edge case the finding mentions (null, empty, nested, "what if"),
   check whether it can actually occur:
   - Open the relevant type definition — is the field nullable?
   - Trace upstream guards — does the call site guard the case already?
   - Check the data shape produced by the backend / parent — does that case exist in practice?

4. WORDING — Flag terms like "recurses", "all", "every", "always", "never", "duplicated",
   "only consumer". For each, verify the code actually matches the word.

5. DIVERGENCE (only if the finding cites duplication) — Open all alleged sites. Confirm
   they receive the same input shape and run on overlapping cases. If they operate on
   different inputs (top-level vs. children, viewer-only vs. editor-only), the alleged
   divergence is scoped difference, not duplication.

6. SMELL EVIDENCE GATE (only for rigidity / fragility / immobility / viscosity findings) —
   each of these has one piece of evidence without which the finding is a lecture:
   - Rigidity: does the claimed list of edit sites actually exist? Open each cited
     ladder/edit site at the head SHA and confirm it switches on the same tag.
   - Fragility: does the named victim consumer actually rely on the old behavior?
     Open it and confirm. "Has many consumers" alone is not evidence.
   - Immobility: do the claimed entanglement imports exist in the file, and are they
     genuinely needed to reach the logic's inputs (not just incidental)?
   - Viscosity: does the cited clean mechanism actually exist at the cited file:line,
     and would it have served this case? If the clean path doesn't exist, REFUTED as
     a PR finding (it may survive as a team-level note).
   (Skip this check for other finding types.)

7. COUNTER-CLAIM — In one sentence, describe the world in which this finding is wrong.
   Then check whether that world is plausible given the evidence you've gathered.

Output (this exact shape):
- Verdict: CONFIRMED / PARTIAL / REFUTED
- Citation check: <pass/fail + 1-line evidence>
- Negative check: <pass/fail + the grep result, or "n/a">
- Reachability check: <pass/fail + 1-line evidence per edge case>
- Wording check: <pass/fail + suggested corrections>
- Divergence check: <pass/fail + evidence, or "n/a">
- Smell evidence gate: <pass/fail + evidence, or "n/a">
- Counter-claim plausibility: <implausible / plausible — needs more evidence>
- Recommended action: keep / rewrite / drop

If REFUTED or PARTIAL, explain in 2–3 lines what would need to change to make the
finding correct (or whether it should be dropped entirely).
```

## Acting on the verdict

- **CONFIRMED** → proceed to draft the PR comment
- **PARTIAL** → rewrite the finding using the verifier's evidence and re-verify, *or* accept the narrower scope the verifier proved
- **REFUTED** → drop the finding entirely, *or* downgrade it to a non-inline question in the top-level review body (e.g. "I had a question about X — is the rule at Y duplicated, or am I reading it wrong?")

A refuted finding is not a failed review — it's the review working. The cost of dropping a phantom finding is small; the cost of posting one is the PR author's time plus the next reviewer's trust in your other findings.
