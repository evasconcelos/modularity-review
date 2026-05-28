# PR Comment Templates

Ready-to-adapt templates for the five most common must-fix findings. Use as a starting point — adjust file paths, line numbers, and tone for the actual PR.

## Template 1 — Wrong-home generic primitive

Use when a generic-looking UI primitive sits inside a feature module but is consumed across packages.

> `<Symbol>` is a generic primitive (just `<list the props it actually takes — confirm zero domain coupling>`), but it's currently scoped to `<feature module>` and `<consumer>` already reaches across packages to import it. That's the deep-import-past-`index.ts` pattern we usually try to avoid.
>
> Could we promote this to `packages/<X>/ui/<Symbol>/` (own folder + `index.ts`) and import via `@ui/<Symbol>`? Matches the existing `<list 2–3 sibling primitives>` pattern — keeps `<consumer package>` pointing at a shared primitive instead of a sibling feature's internals.

## Template 2 — Domain rule duplicated and divergent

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

## Template 3 — Persona/role identity in DOM/CSS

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

## Template 4 — Cross-package deep import

Use when a consumer reaches across packages into a sibling feature's private file.

> This is a cross-package deep import — `<consumer package>` is reaching into `<other package>/<feature>/<private file>`, bypassing `<feature>`'s `index.ts` (which only exports `<the actual public symbol>`).
>
> Two options:
>
> 1. If `<imported symbol>` is genuinely shared and not domain-specific, promote it to the lowest common owner (likely `packages/<X>/ui/` or `packages/<X>/components/`) and import it from there.
> 2. If `<imported symbol>` is feature-specific, expose it through `<feature>/index.ts` deliberately — that way the public API reflects what's actually shared, and changes inside `<feature>` don't silently break `<consumer>`.
>
> Either way, please don't leave a deep import past the barrel — those are the imports that quietly couple modules and make later refactors harder.

## Template 5 — Function declaration between imports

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

## Template 6 — Tests missing for centralized logic

Use as a standalone PR comment (not inline) when the test-coverage checkbox is unchecked and there's notable new logic.

> The "code has tests that cover the changes" box is unchecked, and there's a decent surface here that would benefit:
>
> - `<new helper>` (best home: `<existing spec file>`)
> - `<branching behavior>` — one render test pinning `<the condition>` and `<the visible effect>`
> - `<consumer with multiple modes>` — one test per branch
>
> The `<feature being refactored>` is meaningful enough that I'd rather not land it without coverage, especially since `<related domain logic>` is getting reshaped at the same time.
