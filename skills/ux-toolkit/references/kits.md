# UX Toolkit Kits

## Contents

- [Shadcn UI](#shadcn-ui)
- [Flowbite v5 and v4](#flowbite-v5-and-v4)
- [daisyUI v5](#daisyui-v5)
- [Bootstrap](#bootstrap)
- [Common](#common)
- [Helper Packages](#helper-packages)
- [Custom Kits](#custom-kits)
- [Documentation Sources](#documentation-sources)

---

## Shadcn UI

`--kit=shadcn`. Tailwind CSS 4, based on the Shadcn UI "Nova" reference. Kit packages: npm `shadcn`, `tw-animate-css`; importmap `shadcn/dist/tailwind.css`, `tw-animate-css/dist/tw-animate.css`.

**Setup.** Tailwind through the TailwindBundle (AssetMapper) or the Tailwind guide (Encore). Then:

```bash
php bin/console importmap:require shadcn/dist/tailwind.css tw-animate-css/dist/tw-animate.css
# or: npm install shadcn tw-animate-css
```

In `assets/styles/app.css`: `@import 'tailwindcss'`, the two imports (`../vendor/...` with AssetMapper, `tw-animate-css` and `shadcn/tailwind.css` with Encore), `@custom-variant dark (&:is(.dark *))`, an `@theme inline` block mapping `--color-*` to the CSS variables and the radius scale to `--radius`, the `:root` and `.dark` oklch variables (`--background`, `--foreground`, `--card`, `--popover`, `--primary`, `--secondary`, `--muted`, `--accent`, `--destructive`, `--border`, `--input`, `--ring`, `--chart-1` to `--chart-5`, `--sidebar-*`, `--radius: 0.625rem`), and `@layer base { * { @apply border-border outline-ring/50; } body { @apply bg-background text-foreground; } }`. Copy the exact block from the kit page or `kits/shadcn/INSTALL.md`.

**Components (64):** accordion, alert, alert-dialog, aspect-ratio, attachment, avatar, badge, breadcrumb, bubble, button, button-group, calendar, card, carousel, checkbox, code-block, collapsible, combobox, command, context-menu, date-picker, dialog, drawer, dropdown-menu, empty, field, form, hover-card, input, input-group, input-otp, item, kbd, label, marker, menubar, message, message-scroller, native-select, navigation-menu, pagination, popover, progress, questionnaire, radio-group, resizable, scroll-area, select, separator, sheet, sidebar, skeleton, slider, sonner, spinner, switch, table, tabs, textarea, toast, toggle, toggle-group, tooltip, trace.

**Blocks (26):** login-01 to login-05, signup-01 to signup-05, sidebar-01 to sidebar-16. A block is a complete section built from components: `login-01` installs `LoginForm.html.twig` and the button, card, field and input recipes.

**Button props:** `variant` (default, secondary, destructive, outline, ghost, link), `size` (default, xs, sm, lg, icon, icon-xs, icon-sm, icon-lg), `as` (button, a).

**Extra packages:** calendar and date-picker need `twig/intl-extra`; carousel needs `embla-carousel` and `embla-carousel-autoplay`. Since Symfony UX 3.6+, `select` is a custom `Select:*` component (use `native-select` for a native element), and toasts are `Sonner:Toast`. Since Symfony UX 3.8+, `Dialog:Content` is a native `<dialog closedby="any">` opened with `command` / `commandfor`.

---

## Flowbite v5 and v4

`--kit=flowbite-5` or `--kit=flowbite-4`. Tailwind CSS 4 with the Flowbite design of that major version. Kit packages (`flowbite-5`): npm `flowbite@^5`; importmap `flowbite@^5`, `flowbite/dist/flowbite.min.css@^5`. The `flowbite-4` kit pins `^4` the same way. Both kits share the `flowbite` package, so an app uses one of them.

**Setup.** Tailwind as above, then `php bin/console importmap:require flowbite@^5` (or `npm install flowbite@^5`; `@^4` for `flowbite-4`). In `app.css`: `@import 'tailwindcss'`, `@source "../vendor/flowbite"` (`../../node_modules/flowbite` with Encore), the dark `@custom-variant`, and the `@theme` and `.dark` token blocks from `kits/flowbite-5/INSTALL.md` (or `kits/flowbite-4/INSTALL.md`). Import `flowbite` in `assets/app.js`.

**Components, `flowbite-5` (57):** accordion, alert, avatar, badge, banner, bottom-navigation, breadcrumb, button, button-group, card, carousel, chat-bubble, checkbox, clipboard, collapse, datepicker, device-mockup, drawer, dropdown, file-input, floating-label, footer, gallery, indicator, input, jumbotron, kbd, label, list-group, mega-menu, modal, navbar, number-input, pagination, phone-input, popover, progress, qr-code, radio, range, rating, search-input, select, sidebar, skeleton, speed-dial, spinner, stepper, table, tabs, textarea, timeline, timepicker, toast, toggle, tooltip, video.

**Components, `flowbite-4` (22):** alert, avatar, badge, button, button-group, card, checkbox, dropdown, indicator, input, kbd, label, modal, pagination, radio, select, skeleton, spinner, table, tabs, textarea, toggle.

**Button props** (both kits): `variant` (brand, secondary, tertiary, success, danger, warning, dark, ghost, outline, outline-brand, outline-success, outline-danger, outline-warning), `size` (default, xs, sm, lg, xl, icon, icon-xs, icon-sm), `shape` (rounded, pill). The modal controller is `flowbite-modal`, and triggers spread `{{ ...modal_trigger_attrs }}`; `flowbite-5` adds `drawer_trigger_attrs`, `popover_trigger_attrs`, `tooltip_trigger_attrs` and more on the same pattern.

---

## daisyUI v5

`--kit=daisyui-5`. Tailwind CSS 4 with daisyUI v5, a Tailwind plugin that adds semantic classes (`btn`, `card`, `modal`) and themes. The kit declares no global package, so `ux:install` never prints daisyUI: set it up yourself.

**Setup.** With Encore: `npm install daisyui@^5`, then `@import 'tailwindcss';` and `@plugin 'daisyui';` in `app.css`. With AssetMapper and the TailwindBundle (standalone Tailwind, no `node_modules`), download the plugin file and load it relatively:

```bash
curl -sLo assets/styles/daisyui.mjs https://github.com/saadeghi/daisyui/releases/download/v5.8.1/daisyui.mjs
```

```css
/* assets/styles/app.css */
@import 'tailwindcss';
@source not './daisyui{,*}.mjs';
@plugin './daisyui.mjs';
```

Commit `daisyui.mjs`; download a newer v5 release to upgrade. Themes follow the browser (`light` / `dark`); force one with `<html data-theme="dark">`.

**Components (56):** accordion, alert, avatar, badge, breadcrumbs, button, card, carousel, chat, checkbox, collapse, countdown, diff, divider, dock, drawer, dropdown, fab, fieldset, file-input, filter, footer, hero, indicator, input, join, kbd, label, link, list, loading, mask, megamenu, menu, modal, navbar, otp, progress, radial-progress, radio, range, rating, select, skeleton, stack, stat, status, steps, swap, table, tabs, textarea, timeline, toast, toggle, tooltip.

**Button props:** `color` (default, neutral, primary, secondary, accent, info, success, warning, error), `variant` (default, outline, dash, soft, ghost, link), `size` (xs, sm, md, lg, xl), `shape` (default, square, circle), `wide`, `block`, `as` (button, a). Modal, drawer, dropdown and tooltip triggers spread `{{ ...modal_trigger_attrs }}`, `{{ ...drawer_trigger_attrs }}`, `{{ ...dropdown_trigger_attrs }}` and `{{ ...tooltip_trigger_attrs }}`.

---

## Bootstrap

`--kit=bootstrap`. Bootstrap 5.3, with its own CSS. Kit packages: npm `bootstrap@^5.3.9`; importmap `bootstrap`, `bootstrap/dist/css/bootstrap.min.css`.

**Setup.**

```bash
php bin/console importmap:require bootstrap bootstrap/dist/css/bootstrap.min.css
```

```javascript
// assets/app.js
import 'bootstrap/dist/css/bootstrap.min.css';
import 'bootstrap';
```

**Components (25):** accordion, alert, badge, breadcrumb, button, button-group, card, carousel, close-button, collapse, dropdown, figure, list-group, modal, navbar, navs-tabs, offcanvas, pagination, placeholder, popover, progress, scrollspy, spinner, toast, tooltip. Interactive ones rely on Bootstrap's JavaScript.

**Button props:** `tag` (button, a, input), `type`, `href`, `color`, `outline`, `size` (sm, lg), `disabled`, `value`, `content`.

---

## Common

`--kit=common`. Unstyled helpers for any design system, mostly Stimulus behaviors, ready to use with zero global setup.

**Components (8):**

| Recipe | Usage | Needs |
|--------|-------|-------|
| `clipboard` | `data-controller="clipboard"`: copy a value or an element's text, with copied feedback | |
| `closeable` | `data-controller="closeable"`: remove the element on dismiss, optionally after a delay | |
| `logout-link` | `<twig:LogoutLink>Logout</twig:LogoutLink>` | `symfony/security-bundle`, a POST logout route with CSRF |
| `password-strength` | `data-controller="password-strength"` around an `input` target: scores 0 to 4 like the `PasswordStrength` constraint, drives `meter` and `label` targets, `minScore` makes weaker passwords invalid | |
| `password-visibility` | Show / hide a password input (controller only) | |
| `post-link` | `<twig:PostLink href="..." csrfTokenId="..." method="DELETE" confirm="...">`: a link submitted as a form (`method` defaults to `POST`, others are spoofed with `_method`) | `symfony/security-csrf`, a `csrf-protection` Stimulus controller |
| `sortable` | `data-controller="sortable"` (controller only) | `sortablejs` |
| `tooltip` | `data-controller="tooltip"`: tooltip from a `content` value or the native `title`, rendered in `<body>` | `@floating-ui/dom` |

---

## Helper Packages

Recipes list these as Composer dependencies; `ux:install` prints them.

| Helper | Package | Used for |
|--------|---------|----------|
| `html_cva()`, `html_classes()`, `html_attr_type()` | `twig/html-extra` + `twig/extra-bundle` | Variants, conditional classes, Stimulus attribute merging |
| `tailwind_classes`, `tailwind_merge` | `tales-from-a-dev/twig-tailwind-extra` | Merging Tailwind classes so the caller's classes win |
| `<twig:ux:icon>` | `symfony/ux-icons` | `lucide:` icons (Shadcn UI), `flowbite:` icons |
| Anonymous components, `provide()` / `inject()` | `symfony/ux-twig-component` ^3.5 | Every recipe |

---

## Custom Kits

**Kit `manifest.json`** (schema `schema-kit-v1.json`):

```json
{
    "name": "Acme UI",
    "description": "Components for the Acme design system.",
    "license": "MIT",
    "homepage": "https://github.com/acme/ui-kit",
    "dependencies": {
        "composer": ["twig/html-extra:^3.24.0"],
        "importmap": ["acme-ui@^2", "acme-ui/dist/acme.css@^2"],
        "npm": ["acme-ui@^2"]
    },
    "copy-files": {
        "assets/fonts/": "assets/fonts/"
    }
}
```

`name`, `description`, `license` and `homepage` (a URL) are required; `color`, `icon`, `dependencies` and `copy-files` are optional. Kit `copy-files` ship kit-global files (fonts, for instance): `ux:install` copies them with every recipe of the kit, with the same rules and prompts as recipe files. An `importmap` or `npm` entry can carry a version constraint after `@`, printed as is in the "Next steps" commands. An `INSTALL.md` next to it documents the setup.

**Recipe `<folder>/manifest.json`** (schema `schema-kit-recipe-v1.json`):

```json
{
    "$schema": "../vendor/symfony/ux-toolkit/schema-kit-recipe-v1.json",
    "type": "component",
    "name": "Button",
    "copy-files": {
        "templates/components/": "%COMPONENTS_DIR%/",
        "assets/controllers/": "%CONTROLLERS_DIR%/"
    },
    "dependencies": {
        "recipe": ["badge"],
        "composer": ["symfony/ux-twig-component:^3.5"],
        "npm": ["@floating-ui/dom@^1.7.0"],
        "importmap": ["@floating-ui/dom"]
    }
}
```

- `type` (`component` or `block`) and `name` are required. `version-added` is optional.
- `copy-files` maps a source path to a destination; the only placeholders are `%COMPONENTS_DIR%` and `%CONTROLLERS_DIR%` (since Symfony UX 3.7+), paths stay inside the kit (`..` is refused), and destinations stay out of `.git` directories.
- Recipes are the folders holding a `manifest.json` directly under the kit; their folder name is the install name, and `dependencies.recipe` uses folder names too.
- A `README.md` per recipe documents it. Props are documented with `## <type> <description>` lines inside `{% props %}`, blocks with `{##- description -#}`.

**Tools:** `vendor/bin/ux-toolkit-kit-create` scaffolds a kit in the current directory, `vendor/bin/ux-toolkit-kit-lint` validates it (`--fail-on-warning`), `vendor/bin/ux-toolkit-kit-debug` lists each recipe's files and dependencies. The scaffolded `Button/manifest.json` lacks the required `"type": "component"`: add it before installing from the kit.

**Distribution:** push the kit to the root of a GitHub repository and install with `--kit=github.com/acme/ui-kit:v1.0` (default ref `main`). Tag the repository with the `symfony-ux-toolkit` topic so others find it.

---

## Documentation Sources

- Bundle docs (HTML): https://symfony.com/bundles/ux-toolkit
- Source of those docs (RST): https://github.com/symfony/ux/blob/3.x/src/Toolkit/doc/index.rst
- Find component recipes in the [Symfony UX Markdown index](https://ux.symfony.com/llms.txt). The Markdown path is `/toolkit/kits/<kit>/components/<recipe>.md`, for example [Clipboard](https://ux.symfony.com/toolkit/kits/common/components/clipboard.md).
- Kit setup: the HTML kit pages (`https://ux.symfony.com/toolkit/kits/<kit>`) or `kits/<kit>/INSTALL.md` in the package
