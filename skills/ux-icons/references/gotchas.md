# UX Icons Gotchas & Debugging

## Contents

- [Icon Not Found](#icon-not-found)
- [On-Demand Not Working](#on-demand-not-working)
- [Default Attributes Conflicts](#default-attributes-conflicts)
- [Attribute Removal](#attribute-removal)
- [Production Deployment](#production-deployment)
- [SVG File Requirements](#svg-file-requirements)
- [Rendered Markup in Tests](#rendered-markup-in-tests)
- [TwigComponent Required for HTML Syntax](#twigcomponent-required-for-html-syntax)

## Icon Not Found

### Wrong Name Format

```twig
{{ ux_icon('lucide/arrow-right') }}    {# WRONG: slash #}
{{ ux_icon('lucide:arrow-right') }}    {# RIGHT: colon separator #}

{{ ux_icon('lucide:ArrowRight') }}     {# WRONG: camelCase #}
{{ ux_icon('lucide:arrow-right') }}    {# RIGHT: kebab-case #}
```

### Local Icon Path Mismatch

```
assets/icons/header/logo.svg     → ux_icon('header:logo')      RIGHT
assets/icons/header/logo.svg     → ux_icon('header/logo')      WRONG
assets/icons/Header/Logo.svg     → ux_icon('header:logo')      WRONG (case-sensitive)
```

### Missing Iconify Prefix

```twig
{{ ux_icon('arrow-right') }}           {# looks in local icons only #}
{{ ux_icon('lucide:arrow-right') }}    {# fetches from Iconify #}
```

---

## On-Demand Not Working

### Iconify Disabled

```yaml
ux_icons:
    iconify:
        enabled: true      # must be true
        on_demand: true     # must be true for development
```

### Network Issues

On-demand requires HTTP access to `api.iconify.design`. If your dev environment has no internet (Docker without network, VPN restrictions), import icons locally:

```bash
php bin/console ux:icons:import lucide:arrow-right
```

### Cache Issues

Clear the cache after config changes:

```bash
php bin/console cache:clear
```

---

## Default Attributes Conflicts

### fill vs stroke Icons

Not `fill`: Lucide and Tabler draw with `stroke`. Setting `fill: currentColor` globally can break them:

```yaml
# PROBLEM: breaks stroke-based icon sets
ux_icons:
    default_icon_attributes:
        fill: currentColor

# RIGHT: use per-set attributes
ux_icons:
    default_icon_attributes: {}
    icon_sets:
        mdi:
            alias: 'mdi'
            icon_attributes:
                fill: currentColor
        lucide:
            alias: 'lucide'
            icon_attributes:
                stroke: currentColor
                fill: none
```

Or keep it simple: most icons work with just `currentColor` on the parent:

```css
.icon {
    color: currentColor;
    width: 1.25em;
    height: 1.25em;
}
```

---

## Attribute Removal

To remove a default attribute for a specific icon set, set it to `false` in the set's `icon_attributes`. Using `false` removes the attribute entirely; using `''` (empty string) keeps it with an empty value.

See [api.md > Attribute Merge Order](api.md#attribute-merge-order) for the full priority chain and a YAML example.

---

## Production Deployment

### Deploy With Local Icons

To deploy without runtime access to Iconify, download the icons and include the resulting SVG files in the release. Run the lock command in an environment that can reach Iconify:

```bash
php bin/console ux:icons:lock
```

Disable on-demand lookup in production so an unexpected missing icon cannot trigger an HTTP request:

```yaml
# config/packages/prod/ux_icons.yaml
ux_icons:
    iconify:
        on_demand: false
```

### Icons With Dynamic Names Are Missing in Production

`ux:icons:lock` discovers literal names in templates and names returned by services implementing `IconFinderInterface`. Register a finder or import every possible dynamic name explicitly. Development `auto_lock` saves only the icons rendered during development. Include those SVGs in the release and verify that they cover every dynamic name.

### ignore_not_found in Production

```yaml
# config/packages/prod/ux_icons.yaml
ux_icons:
    ignore_not_found: true    # renders nothing instead of 500 error
```

---

## SVG File Requirements

Local SVG files must be valid SVG:

```xml
<!-- RIGHT -->
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
    <path d="M12 2L2 22h20L12 2z"/>
</svg>

<!-- WRONG: includes width/height that override sizing -->
<svg width="512" height="512" viewBox="0 0 24 24">
    ...
</svg>
```

Best practice: leave `width`/`height` out of SVG files, and keep `xmlns` and `viewBox`.

### Parts of an SVG Disappear

Rendered icons are sanitized: `<script>`, `<foreignObject>`, `<iframe>`, `<object>`, `<embed>`, `on*` handlers, SMIL animations targeting handlers or links, and `href` values with schemes such as `javascript:` or `data:text/html` are removed. `<style>` is kept. Clear the icon cache after upgrading so cached icons are sanitized too:

```bash
php bin/console cache:clear
```

---

## Rendered Markup in Tests

Icon attributes follow `html_attr()` rules, and local icons carry `xmlns`. Assertions on `ux_icon()` or `<twig:ux:icon>` output must match:

```twig
{{ ux_icon('star') }}                         {# aria-hidden="true" added #}
{{ ux_icon('star', {'aria-label': 'Fav'}) }}  {# no aria-hidden #}
{{ ux_icon('star', {title: null}) }}          {# title omitted #}
{{ ux_icon('star', {'data-on': true}) }}      {# data-on="true" #}
```

Do not add `'aria-hidden': true` by hand: it is automatic, and an explicit value overrides it.

---

## TwigComponent Required for HTML Syntax

```twig
{# This requires symfony/ux-twig-component #}
<twig:ux:icon name="lucide:check" />

{# This works without it #}
{{ ux_icon('lucide:check') }}
```

If you get an error about `twig:ux:icon` not being recognized, install the TwigComponent package:

```bash
composer require symfony/ux-twig-component
```
