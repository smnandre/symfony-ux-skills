<h1 align="center">
  <img src="./symfony-ux-skills.webp" alt="Symfony UX Skills">
</h1>

<p align="center">
  <a href="https://ux.symfony.com/"><img alt="Version" src="https://img.shields.io/badge/Version-3.8-1DB6FE?labelColor=18181b"></a>
  <a href="#codex"><img alt="ChatGPT" src="https://img.shields.io/badge/ChatGPT-%E2%9C%93-9b6cf0?labelColor=18181b"></a>
  <a href="#gemini-cli"><img alt="Gemini" src="https://img.shields.io/badge/Gemini-%E2%9C%93-e056e0?labelColor=18181b"></a>
  <a href="#claude-code"><img alt="Claude" src="https://img.shields.io/badge/Claude-%E2%9C%93-ee6a44?labelColor=18181b"></a>
  <a href="https://github.com/sponsors/smnandre"><img alt="Sponsor" src="https://img.shields.io/badge/Sponsor-%E2%99%A1-ea4aaa?labelColor=18181b"></a>
</p>

Agent skills for building Symfony frontends with [Symfony 
UX](https://ux.symfony.com). 

Each skill gives your coding agent package-specific guidance, examples and references, loaded only when a request needs them ([Agent Skills](https://agentskills.io/specification) standard).

Versions follow Symfony UX releases. These skills target **Symfony UX 3.8**.

## Skills

Start with [`symfony-ux`](skills/symfony-ux/) when choosing a package or combining several. The package skills follow the categories in the [Symfony UX catalogue](https://ux.symfony.com/packages).

### Foundation

| Skill | Use it for | Packagist |
|---|---|---|
| [`stimulus`](skills/stimulus/) | Controllers, targets, values, actions and client-side UI behavior | [`symfony/stimulus-bundle`](https://packagist.org/packages/symfony/stimulus-bundle) |
| [`turbo`](skills/turbo/) | Turbo Drive navigation, Turbo Frames, Turbo Streams and Mercure broadcasts | [`symfony/ux-turbo`](https://packagist.org/packages/symfony/ux-turbo) |
| [`twig-component`](skills/twig-component/) | Reusable Twig UI components with props, blocks and attributes | [`symfony/ux-twig-component`](https://packagist.org/packages/symfony/ux-twig-component) |
| [`live-component`](skills/live-component/) | Reactive PHP and Twig components, live search, dependent selects and form validation | [`symfony/ux-live-component`](https://packagist.org/packages/symfony/ux-live-component) |

### Media

| Skill | Use it for | Packagist |
|---|---|---|
| [`ux-icons`](skills/ux-icons/) | SVG icons in Twig, local files, Iconify sets and offline deployment | [`symfony/ux-icons`](https://packagist.org/packages/symfony/ux-icons) |
| [`ux-map`](skills/ux-map/) | Leaflet and Google Maps with markers, shapes and LiveComponent integration | [`symfony/ux-map`](https://packagist.org/packages/symfony/ux-map) |
| [`ux-image`](skills/ux-image/) | Responsive images through image CDNs, with presets, `srcset` and `sizes` | [`symfony/ux-image`](https://packagist.org/packages/symfony/ux-image) |
| [`ux-chartjs`](skills/ux-chartjs/) | Chart.js charts built in PHP, browser callbacks and live chart updates | [`symfony/ux-chartjs`](https://packagist.org/packages/symfony/ux-chartjs) |

### Forms

| Skill | Use it for | Packagist |
|---|---|---|
| [`ux-autocomplete`](skills/ux-autocomplete/) | Searchable Symfony form selects with Tom Select, local options or Ajax | [`symfony/ux-autocomplete`](https://packagist.org/packages/symfony/ux-autocomplete) |
| [`ux-upload`](skills/ux-upload/) | Replacing `FileType` with `UploadType` for previews, dropzones, browser validation and resumable uploads | [`symfony/ux-upload`](https://packagist.org/packages/symfony/ux-upload) |

### Navigation

| Skill | Use it for | Packagist |
|---|---|---|
| [`ux-pagination`](skills/ux-pagination/) | Numbered, lookahead or cursor pagination for Doctrine queries, arrays and APIs | [`symfony/ux-pagination`](https://packagist.org/packages/symfony/ux-pagination) |
| [`ux-router`](skills/ux-router/) | Symfony routes in JavaScript and TypeScript with `path()` and `url()` | [`symfony/ux-router`](https://packagist.org/packages/symfony/ux-router) |
| [`ux-translator`](skills/ux-translator/) | Symfony translations in JavaScript, including ICU messages and type-checked keys | [`symfony/ux-translator`](https://packagist.org/packages/symfony/ux-translator) |
| [`ux-notify`](skills/ux-notify/) | Native browser notifications from Symfony Notifier over Mercure | [`symfony/ux-notify`](https://packagist.org/packages/symfony/ux-notify) |
| [`ux-calendar-link`](skills/ux-calendar-link/) | Add-to-calendar links for Google, Outlook, Office 365 and `.ics` files | [`symfony/ux-calendar-link`](https://packagist.org/packages/symfony/ux-calendar-link) |

### Design System

| Skill | Use it for | Packagist |
|---|---|---|
| [`ux-css`](skills/ux-css/) | Atomic CSS classes from design tokens with `css()`, conditions and breakpoints | [`symfony/ux-css`](https://packagist.org/packages/symfony/ux-css) |
| [`ux-toolkit`](skills/ux-toolkit/) | Installing and customizing Twig components and blocks from UI kits with `ux:install` | [`symfony/ux-toolkit`](https://packagist.org/packages/symfony/ux-toolkit) |

### Bridges

| Skill | Use it for | Packagist |
|---|---|---|
| [`ux-native`](skills/ux-native/) | Hotwire Native iOS and Android apps, path configuration, modals and Bridge controllers | [`symfony/ux-native`](https://packagist.org/packages/symfony/ux-native) |

### Dev Tools

| Skill | Use it for | Packagist |
|---|---|---|
| [`ux-inspector`](skills/ux-inspector/) | Inspecting Stimulus controllers, LiveComponents and Turbo behavior in the browser | [`symfony/ux-inspector`](https://packagist.org/packages/symfony/ux-inspector) |

## Installation

### Claude Code

```bash
claude plugin marketplace add smnandre/symfony-ux-skills
claude plugin install symfony-ux-skills@symfony-ux-skills
```

### Codex

```bash
codex plugin marketplace add smnandre/symfony-ux-skills
codex plugin add symfony-ux-skills@symfony-ux-skills
```

### Gemini CLI

```bash
gemini extensions install https://github.com/smnandre/symfony-ux-skills
```

### Other agents

```bash
npx skills add smnandre/symfony-ux-skills
```

<details>
<summary>From a local checkout</summary>

```bash
# Claude Code: load the plugin from the checkout
claude --plugin-dir /path/to/symfony-ux-skills

# Or copy the skills into your project
mkdir -p .claude/skills && cp -r skills/* .claude/skills/      # Claude Code
mkdir -p .agents/skills && cp -r skills/* .agents/skills/      # Codex
mkdir -p ~/.gemini/skills && cp -r skills/* ~/.gemini/skills/  # Gemini CLI
```

</details>

## Contributing

Contributions are welcome. Visit the [project on GitHub](https://github.com/smnandre/symfony-ux-skills)
to [report a bug](https://github.com/smnandre/symfony-ux-skills/issues/new),
[suggest a feature](https://github.com/smnandre/symfony-ux-skills/issues/new), or
[open a pull request](https://github.com/smnandre/symfony-ux-skills/pulls).

## Sponsor

I am [Simon André](https://github.com/smnandre), and I write and maintain these skills. If they help you, you can [support my work](https://github.com/sponsors/smnandre). Thank you!

## License

[MIT](LICENSE). See [NOTICE](NOTICE) for the Symfony trademark and logo policy.
