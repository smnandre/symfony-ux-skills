# UX CSS Reference

## Contents

- [Configuration](#configuration)
- [Value Syntax](#value-syntax)
- [Conditions](#conditions)
- [Preflight](#preflight)
- [Validation](#validation)
- [Editors and Static Analysis](#editors-and-static-analysis)
- [Bundlers and Deployment](#bundlers-and-deployment)
- [Differences From Panda CSS](#differences-from-panda-css)

## Configuration

```yaml
# config/packages/ux_css.yaml (defaults)
ux_css:
    default_tokens: null            # "panda" adds the Panda CSS default tokens
    tokens: {}                      # raw values by category
    semantic_tokens: {}             # "{category.path}" references, "base" + conditions
    conditions: {}                  # add or replace: selector with "&", or an at-rule
    breakpoints: {}                 # replaces sm/md/lg/xl/2xl entirely
    strict_tokens: true             # token-bound properties only accept tokens or [raw]
    strict_property_values: true    # keyword properties only accept their keywords
    preflight: false                # true, or { scope: '.reset', level: parent|element }
    static_css:
        css:
            - properties: {}        # property => [values] or ['*']
              conditions: []        # condition names (no underscore) and breakpoints
              responsive: false     # also every breakpoint
```

`php bin/console config:dump-reference ux_css` prints the same reference.

### Tokens

- 23 fixed categories (as Panda): `colors`, `sizes`, `spacing`, `fonts`, `fontSizes`, `fontWeights`, `lineHeights`, `radii`, `shadows`, `easings`, `durations`, `zIndex`, `letterSpacings`, `borders`, `borderWidths`, `blurs`, `opacity`, `cursor`, `aspectRatios`, `gradients`, `assets`, `animations`, `containerNames`.
- `default_tokens: panda` fills every category except `zIndex`, `borderWidths`, `opacity`, `cursor`, `gradients`, `assets`, `containerNames`.
- Nested groups (`blue.500`), a group value under `DEFAULT`, or Panda's `{ value: ..., description: ... }` form.
- `fonts` and `shadows` tokens can be lists (joined with commas); `easings` can be four cubic-bezier numbers; `shadows`, `borders`, `gradients`, `assets` can be objects under `value`.
- References work inside longer values: `focus: '0 0 0 3px {colors.blue.500}'`.
- A category with no token at all accepts any CSS value for its properties (`borderWidth: '1px'` without `borderWidths` tokens).
- CSS variable names: category then path with dashes (`--colors-blue-500`); breakpoints too (`--breakpoints-md`).

### Properties per Category

| Category | Properties (and shorthands) |
|----------|-----------------------------|
| `colors` | `color`, `background`/`bg`, `backgroundColor`/`bgColor`, `borderColor` (and sides), `outlineColor`, `ringColor`, `fill`, `stroke`, `caretColor`, `accentColor`, `textDecorationColor`, `shadowColor`, `gradientFrom`/`Via`/`To`, `divideColor`, `scrollbarColor` |
| `spacing` | `padding`/`p` (and sides, `px`, `py`), `margin`/`m` (and sides), `gap`, `columnGap`, `rowGap`, `inset` (and sides), `top`, `right`, `bottom`, `left`, `borderSpacing`, `scrollMargin*`, `scrollPadding*` |
| `sizes` | `width`/`w`, `height`/`h`, `minW`, `maxW`, `minH`, `maxH`, `inlineSize`, `blockSize`, `boxSize`, `flexBasis`, `scrollbarWidth` |
| `radii` | `borderRadius`/`rounded` and every corner (`roundedTop`, `roundedTopLeft`...) |
| `shadows` | `boxShadow`/`shadow`, `textShadow` |
| `borders` | `border` (and sides), `outline`, `ring` |
| `borderWidths` | `borderWidth` (and sides), `outlineWidth`, `ringWidth`, `strokeWidth`, `divideX`, `divideY` |
| `fonts`, `fontSizes`, `fontWeights`, `lineHeights`, `letterSpacings` | `fontFamily`, `fontSize`, `fontWeight`, `lineHeight`, `letterSpacing` |
| `durations` | `transitionDuration`, `transitionDelay`, `animationDuration`, `animationDelay` |
| `easings` | `transitionTimingFunction`, `animationTimingFunction` |
| `blurs` | `blur`, `backdropBlur` |
| `gradients` | `bgGradient`, `bgLinear`, `bgRadial`, `textGradient` |
| `assets` | `bgImage`, `listStyleImage` |
| `zIndex`, `opacity`, `cursor`, `aspectRatios`, `animations`, `containerNames` | the property of the same name |

Properties outside every category take their keywords, numbers or any string (`gridTemplateColumns: 'repeat(3, 1fr)'`). Every property accepts `inherit`, `initial`, `unset`, `revert`, `revert-layer`.

---

## Value Syntax

| Form | Example | Result |
|------|---------|--------|
| Token | `color: 'primary'` | `c_primary`, `color: var(--colors-primary)` |
| Raw value | `w: '[37ch]'` | `w_[37ch]` |
| Opacity | `bg: 'primary/50'` | `color-mix()` |
| Negative | `mt: '-md'` | negative spacing token |
| Variable | `gap: 'var(--card-gap)'` | used as is |
| Important | `color: 'primary!'` or `'primary!important'` | `!important` |
| Token in a longer value | `'1px solid token(colors.blue.500, gray)'` | `var(--colors-blue-500, gray)` |
| Token in an at-rule key | `'@media (min-width: token(sizes.prose))'` | raw value (`65ch`) |
| Custom property | `'--card-gap': '[1rem]'` | sets the variable |

`{category.path}` is configuration syntax only; in `css()` use `token()`. A token-bound property needs brackets around a value using `token()`: `shadow: '[0 0 0 3px token(colors.blue.500)]'`.

Forbidden in values (even inside strings): `;`, `{`, `}`, `\`, `<`, CSS comments, line breaks in strings, unbalanced quotes. Instead of escapes (`'"\2192"'`), write characters directly (`content: '"→"'`). Keep quotes out of selector and at-rule keys.

Class names: conditions, a short property name and the value (`p_md`, `c_blue.500`, `hover:c_primary`, `md:p_lg`). The same style always yields the same class.

---

## Conditions

| Condition | Selector |
|-----------|----------|
| `_hover` | `&:is(:hover, [data-hover])` |
| `_focus` | `&:is(:focus, [data-focus])` |
| `_focusVisible` | `&:is(:focus-visible, [data-focus-visible])` |
| `_active` | `&:is(:active, [data-active])` |
| `_disabled` | `&:is(:disabled, [disabled], [data-disabled], [aria-disabled=true])` |
| `_checked` | `&:is(:checked, [data-checked], [aria-checked=true], [data-state="checked"])` |
| `_invalid` | `&:is(:invalid, [data-invalid], [aria-invalid=true])` |
| `_expanded` | `&:is([aria-expanded=true], [data-expanded], [data-state="expanded"])` |
| `_open` | `&:is([open], [data-open], [data-state="open"], :popover-open)` |
| `_placeholder` | `&::placeholder, &[data-placeholder]` |
| `_before`, `_after` | `&::before`, `&::after` |
| `_first`, `_last`, `_even`, `_odd` | child pseudo-classes |
| `_dark`, `_light` | `.dark &`, `.light &` |
| `_osDark` | `@media (prefers-color-scheme: dark)` |
| `_motionReduce` | `@media (prefers-reduced-motion: reduce)` |
| `_print` | `@media print` |
| `_group*` | ancestor with class `group` (`_groupHover`...) |
| `_peer*` | previous sibling with class `peer` (`_peerFocus`...) |

All other Panda CSS conditions are available. Custom conditions are declared without the underscore and must contain `&` or start with `@`. A breakpoint cannot be named like a property (`p`, `color`).

Breakpoints are written in `rem` in media queries (`md` gives `@media screen and (min-width: 48rem)`).

---

## Preflight

```yaml
ux_css:
    preflight: true                                # whole page
    # preflight: { scope: '.reset', level: parent } # inside .reset
    # preflight: { scope: '.reset', level: element } # on elements matching .reset
```

Writes Panda's reset in the `reset` layer, first in the file.

---

## Validation

Checked when Twig compiles the template (dev error page, `lint:twig`, and `cache:warmup` outside debug, which fails the build):

| Mistake | Message |
|---------|---------|
| Unknown property | `Unknown property "colr". Did you mean "color"?` |
| Unknown condition | `Unknown condition "_hovr". Did you mean "_hover"?` |
| Unknown breakpoint | `Unknown property "mdd". Did you mean "md"?` |
| Unknown token | `Unknown colors token "primry". Did you mean "primary"?` |
| Raw value without brackets | `Unknown sizes token "37ch". Write a raw value between brackets, like "[37ch]".` |
| Invalid keyword | `Invalid value "flexx" for "display". Did you mean "flex"?` |
| `base` at the top level | `"base" can only be used inside a conditional value...` |
| Several arguments | `css() takes a single hash of styles.` |

Runtime values are checked in debug mode only (Twig runtime error); outside debug they only compute class names. Configuration mistakes (unknown category, unknown or circular references, unknown condition in a semantic token) fail at container build.

In dev, a template with a mistake is skipped when the CSS file is first written, so the app still boots; the error appears when the page using it is opened.

---

## Editors and Static Analysis

`config/reference_css.php` (debug mode, commit it) declares `Symfony\UX\Css\CssReference` with a `CssStyles` PHPDoc array shape and a `TOKENS` constant (token values for editor previews). PhpStorm with the Symfony plugin (2026.2.314+) and Symfony Language Tools (0.24.0+) complete `css()` keys and values. For PHPStan on PHP code calling the runtime:

```yaml
# phpstan.neon
parameters:
    scanFiles:
        - config/reference_css.php
```

---

## Bundlers and Deployment

- AssetMapper rewrites the `@import` to the versioned file; `asset-map:compile` copies it to `public/assets/` (run after `cache:warmup`).
- Reprise / Encore: keep watch mode running in dev (the bundle rewrites the file during requests); on CI or a fresh checkout, run `cache:warmup` before `npm run build`.
- Minifiers may drop the `@layer tokens, utilities;` statement; the layer order stays the same.
- Cost: compile-time hashes are free at render; runtime values 1 to 10 µs per call; dev check of 200 templates about 2 ms per request.

---

## Differences From Panda CSS

Same class names and CSS for the same configuration (verified against Panda's test suite), except:

- `strict_tokens` and `strict_property_values` are on by default (off in Panda), and CSS-wide keywords are always accepted;
- stricter value characters (see above);
- one hash per `css()` call;
- configuration in YAML or PHP under `ux_css`;
- `*` in `static_css` also works on shorthands;
- the file only declares the layers it writes; declare the full order in your stylesheet;
- not yet supported: recipes, slot recipes, patterns, text/layer/animation styles, themes, the `hash` option, global CSS, keyframes, custom utilities, W3C design token files.
