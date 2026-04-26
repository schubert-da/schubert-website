# SCSS → Tailwind + CSS migration conventions

Reference for migrating Svelte components from `<style lang="scss">` to a mix of Tailwind utility classes and a small `<style>` block. Conventions established while migrating `HeroSection.svelte`.

## High-level division of labour

| Responsibility                                                          | Where it lives                                          |
| ----------------------------------------------------------------------- | ------------------------------------------------------- |
| Layout primitives (flex, grid, gap, alignment)                          | Tailwind utilities                                      |
| Spacing (padding, margin)                                               | Tailwind utilities                                      |
| Sizing (width, height, max-width)                                       | Tailwind utilities, except calc-based sizing            |
| Colors (background, text, border)                                       | Tailwind utilities via `@theme` aliases                 |
| Font sizes                                                              | Tailwind utilities via `@theme` aliases (`text-size-N`) |
| Borders, border-radius                                                  | Tailwind utilities                                      |
| Transitions (simple)                                                    | Tailwind utilities                                      |
| **Anything with `calc()`**                                              | `<style>` block                                         |
| **Box shadows**                                                         | `<style>` block                                         |
| **`::before` / `::after` pseudo-elements**                              | `<style>` block                                         |
| **Sibling/descendant state selectors** (e.g. `:checked + label .child`) | `<style>` block                                         |
| Custom CSS variables (component-scoped)                                 | `<style>` block                                         |

The principle: **Tailwind for the common case, CSS for anything that hurts to read inline.** A class list packed with `[]`-arbitrary values stops being scannable; pull those out.

## Mobile-first conversion

The original SCSS used `@media (max-width: 800px)` overrides — i.e. desktop-first. Tailwind defaults to mobile-first. **Invert the rules**:

- Default class = mobile value
- `md:` prefix (768px+) = desktop value

Example:

```scss
// before
.title {
	font-size: var(--font-size-3);
	margin-bottom: 2rem;
}
@media (max-width: 800px) {
	.title {
		margin-bottom: 1rem;
	}
}
```

```svelte
<!-- after -->
<h2 class="text-size-3 mb-4 md:mb-8">
```

**Breakpoint mapping**: the project's old `800px` cutoff → Tailwind's `md` breakpoint at `768px`. Close enough; pick `md` unless you need the exact pixel value.

## Tailwind v4 syntax conventions

### Use canonical forms, not arbitrary brackets

The IDE flags these — listen to it.

| Avoid                              | Prefer                                           | Why                                            |
| ---------------------------------- | ------------------------------------------------ | ---------------------------------------------- |
| `p-[3px]`                          | `p-0.75`                                         | spacing scale base = 0.25rem                   |
| `z-[1]`                            | `z-1`                                            | numeric values are first-class                 |
| `delay-[100ms]`                    | `delay-100`                                      | duration/delay accept bare numbers (ms)        |
| `duration-[250ms]`                 | `duration-250`                                   | same                                           |
| `px-[var(--section-padding)]`      | `px-(--section-padding)`                         | v4 CSS-var shorthand                           |
| `text-[length:var(--font-size-3)]` | `text-size-3` (after `@theme` alias)             | named utility                                  |
| `bg-[var(--palette-yellow-muted)]` | `bg-palette-yellow-muted` (after `@theme` alias) | named utility                                  |
| `calc(100%_-_24px_-_3px)`          | `calc(100%-24px-3px)`                            | v4 doesn't need underscores around `-` in calc |

### CSS-var disambiguation for `text-[...]`

`text-[var(--x)]` is ambiguous between text color and font-size. Either:

- Add the type hint: `text-[length:var(--x)]`
- Use v4 typed shorthand: `text-(length:--x)`
- **Best**: register the var under `@theme` so you get a named utility.

### Self-referential `@theme` vars

You can't write `--color-background: var(--color-background)` inside `@theme` — circular. Either declare the literal value in `@theme` (and remove the `:root` definition, since `@theme` writes to `:root` anyway) or pick a different alias name.

## Class attribute ordering: semantic name first

Always lead the class list with a **semantic name** for the element (`section-title`, `image-container`, `chart`, `card`, `toggle-label`, etc.), then follow with Tailwind utilities. The semantic name acts as a label so you can identify the element at a glance without parsing the rest of the class list.

```svelte
<!-- yes -->
<div class="hero-card flex w-full flex-col-reverse items-center gap-6 ...">
<h2 class="section-title mb-4 text-size-3 md:mb-8">
<label class="chart-toggle relative flex h-8 w-20 ...">

<!-- no — semantic role buried -->
<div class="flex w-full flex-col-reverse items-center gap-6 hero-card ...">
```

This works whether or not the semantic class has any associated CSS — even a marker class with no matching `<style>` rule earns its place at the front of the list, because its job is to tell the reader "this is the hero card" before they read the styling.

## Naming convention for CSS hook classes

BEM-ish, kebab-case. Modifiers use `--`:

```svelte
<label class="chart-toggle">
	<span class="chart-toggle-label chart-toggle-label--art">ART</span>
	<span class="chart-toggle-label chart-toggle-label--viz">VIZ</span>
</label>
```

Reserve component-scoped class names for things the `<style>` block actually targets. Don't pre-emptively add hook classes "in case".

## Sibling/descendant state selectors (peer-checked gotcha)

**Tailwind's `peer-checked:` only reaches direct siblings of `.peer`, not descendants of those siblings.** Generated CSS is:

```css
.peer:checked ~ .peer-checked\:foo { ... }
```

So when the trigger is an `<input class="peer">` and you want to style elements _inside_ the sibling `<label>`, Tailwind's variant won't reach them. Two options:

1. **Write the rule in CSS** (preferred — already extracting pseudos anyway):

   ```css
   .peer:checked + .chart-toggle .chart-toggle-label--art {
   	opacity: 1;
   }
   ```

2. **Arbitrary descendant variant in Tailwind** (works, but ugly):
   ```svelte
   <label class="peer-checked:[&_.child]:opacity-100">
   ```

For the original input/label/slider toggle pattern, option 1 is cleaner.

## What to prune during migration

While converting, look for and delete:

- **Dead JS** — variables assigned and never read (e.g. `const textContentElement = ...` that was never used).
- **No-op transitions** — `transition: width 1s ease-in` on an element whose width never animates.
- **Vestigial CSS variables** — `--bottom-margin: 0.6rem` declared and used twice in the same rule; just inline it.

## Checklist for a new conversion

1. Identify each rule in the SCSS block.
2. Map breakpoints: invert `max-width` queries → mobile-first `md:` overrides.
3. Convert layout/spacing/sizing/colour/border to Tailwind utilities. Use `@theme` aliases (`text-size-N`, `bg-palette-*`) for project tokens.
4. Extract to `<style>`: anything with calc(), shadows, pseudo-elements, sibling/descendant selectors, or component-scoped CSS vars.
5. Add BEM-ish hook classes for the extracted rules. Keep marker classes for any JS querySelector usage.
6. Run `pnpm svelte-check` and the build. Address IDE canonical-form suggestions.
7. Visual check in browser — pay attention to pseudo-element styling, peer/sibling state changes, and anything that involves CSS vars set from JS.

## Reference: HeroSection.svelte before/after

- **Before**: ~250 lines of nested SCSS, desktop-first media queries, multiple unused selectors targeting child component internals.
- **After**: ~50 lines of flat CSS in `<style>` block (no SCSS) covering pseudo-elements, calc-based sizing, and sibling-state rules. Everything else is Tailwind utilities on the markup.
