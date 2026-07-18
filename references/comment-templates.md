# PR Comment Templates

Ready-to-adapt templates for the most common must-fix findings. Use as a starting point — adjust file paths, line numbers, and tone for the actual PR.

Template 1 is the flagship — the ownership mismatch this skill is tuned to catch. Note how it carries all four pieces of evidence (usage cited, negative verified, contrast, counter-argument resolved). The others follow the same discipline.

## Template 1 — Ownership mismatch (code filed under a parent that doesn't own it)

Use when a file/folder is co-located under a module that never imports it, and its real consumer is elsewhere. This is the flagship finding — lead with the verified negative and the contrasting sibling.

> `<Symbol>` is filed under `<parent module>/`, but `<parent>` doesn't actually own it. Its only consumer is `<real-consumer-path>:<lines>` — and I checked `<parent's main file>`, which has zero references to it. The co-location implies an ownership that isn't there: `<Symbol>` is a standalone `<thing>` that fetches its own `<data>` and renders `<where>`, so the next person to read this will assume `<parent>` renders it.
>
> The contrast that makes me confident: `<correctly-placed sibling>` *is* genuinely owned here — `<parent's file>:<lines>` imports and renders it. So one of the two new children under `<parent>/` belongs and one doesn't.
>
> (I know `<Symbol>` shares `<shared dependency>` with `<sibling>` — but that lives in `<where the shared dep actually lives>`, so they don't need to be siblings to share it.)
>
> Could we move `<Symbol>/` to `<real consumer's directory>`, next to the code that actually uses it?

## Template 2 — Wrong-home generic primitive

Use when a generic-looking UI primitive sits inside a feature module but is consumed across packages.

> `<Symbol>` is a generic primitive (just `<list the props it actually takes — confirm zero domain coupling>`), but it's currently scoped to `<feature module>` and `<consumer>` already reaches across packages to import it. That's the deep-import-past-`index.ts` pattern we usually try to avoid.
>
> Could we promote this to `packages/<X>/ui/<Symbol>/` (own folder + `index.ts`) and import via `@ui/<Symbol>`? Matches the existing `<list 2–3 sibling primitives>` pattern — keeps `<consumer package>` pointing at a shared primitive instead of a sibling feature's internals.

## Template 3 — Domain rule duplicated and divergent

Use when the same business rule is implemented N different ways across the diff.

> We've got the same "<short description of the rule>" written several different ways across this PR and the surrounding code:
>
> - `<canonical-location>` — `<canonical helper name>` (the canonical one)
> - `<file:line>` — inline `<rough description of what they wrote>`
> - `<file:line>` — local `<callback name>` keyed off `<different variable>`
> - `<file:line>` — canonical helper + ad-hoc `<extra logic>`
>
> The inline versions diverge on edge cases like `<concrete example: nested parents, null status, empty children>` — they'll drift the next time the rule changes.
>
> Could we add `<proposed helper signature>` next to the existing helpers, and have all consumers go through it? Tests can live in `<existing spec file>` alongside the existing coverage.

## Template 4 — Persona/role identity in DOM/CSS

Use when role-named DOM attributes are introduced for styling purposes.

> 🙅 `data-<role>-mode` — let's not start this pattern. It encodes *who the user is* in a DOM attribute purely for styling, and the same idea will inevitably grow `data-<other-role>-mode`. The shared `<component>` ends up with role identity baked into its CSS, which is the wrong direction for a `common/`-level module.
>
> ```tsx
> // current — identity in the DOM, role check in the CSS
> <Box data-<role>-mode={is<Role> ? 'true' : undefined} />
> ```
> ```css
> .<class>[data-<role>-mode='true'] { /* behavior */ }
> ```
>
> The CSS should describe **behavior**, the consumer should decide **when** to apply it. Two options:
>
> **A. Prop → class modifier** (preferred — most explicit):
> ```tsx
> type <Component>Props = { <behaviorProp>?: boolean; /* ... */ };
>
> <Box className={classNames(styles.<class>, <behaviorProp> && styles.<classModifier>)} />
> ```
>
> **B. `data-attr` named after behavior, not identity:**
> ```tsx
> <Box data-<behavior>={<behaviorProp> ? '<value>' : undefined} />
> ```
>
> Either way, the role check moves up to `<parent component>` (which already derives the role context), and `<this component>` gets a clean behavioral API.
>
> **Heads-up for whoever picks this up (incl. AI assistants):** pre-existing `data-state` (and similar) attributes typically come from third-party UI primitives (Radix, headless component libraries, etc.) and are fine — they describe component state, not user identity. The smell here is specifically `data-{role}` / `data-{persona}` attributes invented by us. Please don't mirror this pattern elsewhere in the codebase.

## Template 5 — Cross-package deep import

Use when a consumer reaches across packages into a sibling feature's private file.

> This is a cross-package deep import — `<consumer package>` is reaching into `<other package>/<feature>/<private file>`, bypassing `<feature>`'s `index.ts` (which only exports `<the actual public symbol>`).
>
> Two options:
>
> 1. If `<imported symbol>` is genuinely shared and not domain-specific, promote it to the lowest common owner (likely `packages/<X>/ui/` or `packages/<X>/components/`) and import it from there.
> 2. If `<imported symbol>` is feature-specific, expose it through `<feature>/index.ts` deliberately — that way the public API reflects what's actually shared, and changes inside `<feature>` don't silently break `<consumer>`.
>
> Either way, please don't leave a deep import past the barrel — those are the imports that quietly couple modules and make later refactors harder.

## Template 6 — Function declaration between imports

Use when a `const` / `function` declaration appears between import statements.

> Small one — this `<symbol>` declaration is sitting between two `import` statements:
>
> ```ts
> import { <something> } from '<path>';
>
> const <symbol> = (...) => { ... };
>
> import { <something else> } from '<other path>';
> ```
>
> Hoisting makes it work, but `import/first` should normally fail this (worth a quick check on whether the lint run actually covered this file). Could we move it below all the imports — or better, into `<sibling utils file>` alongside the other helpers?

## Template 7 — Tests missing for centralized logic

Use as a standalone PR comment (not inline) when the test-coverage checkbox is unchecked and there's notable new logic.

> The "code has tests that cover the changes" box is unchecked, and there's a decent surface here that would benefit:
>
> - `<new helper>` (best home: `<existing spec file>`)
> - `<branching behavior>` — one render test pinning `<the condition>` and `<the visible effect>`
> - `<consumer with multiple modes>` — one test per branch
>
> The `<feature being refactored>` is meaningful enough that I'd rather not land it without coverage, especially since `<related domain logic>` is getting reshaped at the same time.

## Template 8 — Rigidity: new ladder on a tag that already has ladders

Use when the diff adds another switch/if-else chain on a type tag that's already switched on elsewhere, or when one logical change forced edits across several modules.

> Adding `<new variant>` makes this the `<N>`th place that switches on `<tag>` — `<file:line>`, `<file:line>`, and `<file:line>` all carry the same ladder, and this PR itself had to touch `<N>` files for what's conceptually one change ("`<the intent, in the author's words>`"). The next variant repeats the whole tour.
>
> Could we fold these into a single lookup so the next variant is one new entry?
>
> ```ts
> const <handlers>: Record<<Tag>, <Handler>> = {
>   <variantA>: <handlerA>,
>   <variantB>: <handlerB>,
> };
> ```
>
> `<existing example in codebase>` already does this for `<other tag>` — same shape, so there's a house pattern to match.

## Template 9 — Fragility: shared surface changed without checking consumers

Use when the diff changes a widely-imported default, constant, shared type, or util's behavior, and you found a specific consumer that relies on the old behavior.

> This changes `<shared thing>`'s `<default/return shape/format>` from `<old>` to `<new>`. `<shared thing>` has `<N>` consumers, and at least `<victim file:line>` depends on the old behavior — `<one line on what breaks there>`.
>
> Could we scope the change instead of editing the shared default? E.g. a new option that defaults to the current behavior, with `<this call site>` opting in:
>
> ```ts
> <helper>(input, { <newOption>: true })
> ```
>
> That keeps the other `<N-1>` consumers exactly as they were.

## Template 10 — Viscosity: data smuggled into a catch-all field

Use when new data lands in a generic field (`metadata`, `extras`, a JSON blob) instead of a real field, and the proper pattern exists elsewhere in the codebase.

> `<new data>` is going into `<catch-all field>` as a stringly-typed blob. I get why — the proper route (`<migration + entity + DTO + mapper, or repo equivalent>`) is more steps — but everything that lands in `<field>` is invisible to the type system, unqueryable, and unvalidated, and it never comes back out. `<clean sibling file:line>` added `<real field>` the proper way and is the pattern to copy.
>
> Could we give this a real field before merge? Happy to pair on the `<migration/boilerplate step>` if that's the blocker.
