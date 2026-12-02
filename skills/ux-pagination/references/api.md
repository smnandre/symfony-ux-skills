# UX Pagination API Reference

## Contents

- [Configuration](#configuration)
- [PaginatorInterface Entry Points](#paginatorinterface-entry-points)
- [Numbered Builder](#numbered-builder)
- [Cursor Builder](#cursor-builder)
- [Results](#results)
- [Twig Function](#twig-function)
- [Themes](#themes)
- [LiveComponent Trait](#livecomponent-trait)
- [Custom Adapters](#custom-adapters)
- [Exceptions (`Symfony\UX\Pagination\Exception\`)](#exceptions-symfonyuxpaginationexception)
- [Console](#console)

## Configuration

```yaml
# config/packages/ux_pagination.yaml
ux_pagination:
    items_per_page: 20
    max_offset: 100000
    page_parameter: page
    cursor_parameter: cursor
    navigation:
        mode: sliding
        size: 5
    theme: '@UXPagination/theme/default.html.twig'
    cursor:
        secret: '%env(UX_PAGINATION_CURSOR_SECRET)%'   # optional, defaults to kernel.secret
    paginators:
        blog:
            items_per_page: 12
            navigation:
                size: 7
```

| Option | Default | Purpose |
|--------|---------|---------|
| `items_per_page` | `20` | Default page size |
| `max_offset` | `100000` | Largest allowed offset |
| `page_parameter` | `page` | Numbered page parameter |
| `cursor_parameter` | `cursor` | Cursor parameter |
| `navigation.mode` | `sliding` | `sliding` (moving window), `fixed` (blocks) or `full` (every page) |
| `navigation.size` | `5` | Window size, block size, or maximum page count for `full` |
| `theme` | default theme | One complete Twig template name |
| `cursor.secret` | `kernel.secret` | Cursor signing secret; never `null` or empty |
| `paginators` | `{}` | Named profiles inheriting the root options |

`theme` and `cursor.secret` are global, shared by every profile. Changing the secret invalidates existing cursor URLs.

### Named Paginators

```php
public function __construct(private readonly PaginatorInterface $blogPaginator) {}

// or
public function __construct(#[Target('blog')] private readonly PaginatorInterface $paginator) {}

// or
public function __construct(
    #[Autowire(service: 'ux_pagination.paginator.blog')]
    private readonly PaginatorInterface $paginator,
) {}
```

Names: letters, digits, dots, dashes, underscores; must start with a letter or underscore.

---

## PaginatorInterface Entry Points

| Method | Use |
|--------|-----|
| `paginate(mixed $source, ?int $page = null, ?int $perPage = null)` | Numbered pagination with defaults, in one call |
| `query(mixed $source)` | Numbered `PaginationBuilder` |
| `fromCallbacks(callable $slice, callable $count)` | Numbered builder over an offset slice callback and a count callback |
| `cursor(mixed $source)` | Cursor builder |

Built-in sources: PHP arrays, Doctrine ORM `QueryBuilder`, Doctrine DBAL `QueryBuilder`. Builders clone the source, so your `QueryBuilder` stays intact.

## Numbered Builder

| Method | Effect |
|--------|--------|
| `perPage(int)` | Page size |
| `sliding(int $size = 5)` | Moving window including the current page; first/last and gaps added outside |
| `fixed(int $size = 10)` | Fixed-size page blocks |
| `full(int $maxPages = 500)` | Every page, guarded by a maximum |
| `lookahead()` | Fetch N+1 rows, skip the count; totals are `null` |
| `total(int\|callable)` | Exact total, callable evaluated lazily and at most once |
| `pageParameter(string)` | Page request parameter |
| `route(string, array)` | Generate links for another named route |
| `queryParameters(array)` | Add parameters to every link |
| `preserveQueryString()` | Keep request query parameters (default) |
| `discardQueryString()` | Drop request query parameters |
| `excludeQueryParameters(...)` | Drop named request parameters |
| `fragment(string)` | URL fragment |
| `path(string)` | Custom path |
| `maxOffset(int)` | Override `max_offset` |
| `throwOnOutOfRange()` | Count now and throw a 404 past the last page |
| `paginate(?int $page = null)` | Build the result |

`lookahead()` cannot be combined with `total()` or `throwOnOutOfRange()`.

## Cursor Builder

| Method | Effect |
|--------|--------|
| `orderBy(string\|array, string)` | Ordered fields and one direction; required for array/ORM/DBAL |
| `perPage(int)` | Page size |
| `cursor(?string)` | Explicit cursor instead of the request value |
| `cursorParameter(string)` | Cursor request parameter |
| `context(string)` | Bind tokens to an application boundary (tenant, shard, filters) |
| `route()`, `queryParameters()`, `preserveQueryString()`, `discardQueryString()`, `excludeQueryParameters()`, `fragment()`, `path()` | Same as numbered |

---

## Results

### Every Result (`PaginationInterface`, iterable, countable, `JsonSerializable`)

| Method / Twig | Returns |
|---------------|---------|
| `getItems()` / `items` | Current slice |
| `count()` / `|length` | Items on this slice |
| `isEmpty()` | Whether the slice is empty |
| `getItemsPerPage()` | Page size |
| `hasPrevious()`, `hasNext()` | Adjacent links available |
| `getPreviousUrl()`, `getNextUrl()` | Nullable URLs |
| `getInfo()` / `info` | Translated summary ("Showing 11-20 of 72") |

### Numbered and Lookahead (`NumberedPaginationInterface`)

| Method | Returns |
|--------|---------|
| `getCurrentPage()` | One-based page |
| `getPageParameterName()` | Page parameter |
| `getTotalItems()`, `getTotalPages()` | Exact values, `null` with lookahead |
| `getFirstItemNumber()`, `getLastItemNumber()` | One-based positions, or `null` |
| `getUrl(int)`, `getFirstUrl()`, `getLastUrl()` | URLs (`getLastUrl()` is `null` without a total) |
| `getPages()` | Entries with `page`, `url`, `isCurrent`, `isGap` |
| `isFirst()`, `isLast()`, `isOutOfRange()` | Boundary state |

### Cursor (`CursorPaginationInterface`)

| Method | Returns |
|--------|---------|
| `getCursor()` | Token that produced this slice |
| `getNextCursor()`, `getPreviousCursor()` | Nullable tokens |
| `getCursorUrl(string)` | URL for a token |

### Concrete Class Conveniences

`Pagination` and `CursorPagination` also offer `map(callable)` (new result with transformed items) and `getLinks()` (API URLs). `Pagination` only: `throwOnOutOfRange()`, `getAbsoluteUrl(int)`, `getMetadata()`.

In Twig, only read strategy-specific properties (`currentPage`, `totalItems`...) when you know the result type, and guard nullable values.

---

## Twig Function

```twig
ux_pagination(
    pagination,
    attributes = {},            {# root <nav> #}
    theme = null,               {# one template, overrides the configured theme #}
    show_info = true,
    navigation_attributes = {}, {# controls container #}
    link_attributes = {},       {# every real link, or a closure #}
)
```

Built-in themes append `class` values to their own; other attributes replace the theme default. `href` always comes from the paginator, whatever `link_attributes` says.

### Twig Component

```twig
<twig:ux:pagination
    :pagination="products"
    theme="@UXPagination/theme/tailwind.html.twig"
    :showInfo="false"
    class="product-pagination"
    :navigationAttributes="{class: 'controls'}"
    :linkAttributes="{class: 'link'}"
/>
```

Function arguments are `snake_case`, component properties `camelCase`. Regular component attributes go on the root `<nav>` and win over an explicit `attributes` map.

### Dynamic Link Attributes

`link_attributes` may be a PHP closure called once per link with `relation` (`previous`, `page`, `next`), `url`, `page` (or `null` for cursors) and `cursor` (or `null` for numbered):

```php
'paginationLinkAttributes' => static fn (array $link): array => [
    'data-page' => $link['page'],
    'data-relation' => $link['relation'],
],
```

```twig
{{ ux_pagination(products, link_attributes: paginationLinkAttributes) }}
```

---

## Themes

| Theme | Notes |
|-------|-------|
| `@UXPagination/theme/default.html.twig` | Semantic markup, `ux-pagination` BEM classes, optional stylesheet |
| `@UXPagination/theme/bootstrap.html.twig` | Bootstrap 5 classes (Bootstrap not installed by the bundle) |
| `@UXPagination/theme/tailwind.html.twig` | Tailwind utilities; register the vendor templates as a Tailwind source |

Blocks: `pagination` (whole rendering and visibility), `info`, `navigation`, `previous`, `pages`, `next`, `previous_label`, `next_label`, `page_label`, `attr`.

Override one block in an application theme:

```twig
{# templates/pagination/application.html.twig #}
{% extends '@UXPagination/theme/bootstrap.html.twig' %}

{% block info %}
    <p class="results-summary">{{ pagination.info }}</p>
{% endblock %}
```

Or override the bundle theme everywhere with a bundle override, extending the original through `@!`:

```twig
{# templates/bundles/UXPaginationBundle/theme/default.html.twig #}
{% extends '@!UXPagination/theme/default.html.twig' %}

{% block previous_label %}&lsaquo; {{ 'Previous'|trans({}, 'UXPaginationBundle') }}{% endblock %}
```

A fully custom theme receives `pagination`, `numbered`, `attributes`, `navigation_attributes`, `link_attributes.previous`, `link_attributes.pages` (indexed by page number), `link_attributes.next` and `show_info`. Keep the `<nav>` landmark, `aria-current="page"`, accessible labels and `rel="prev"` / `rel="next"`.

### Stylesheet Variables

```css
.ux-pagination.product-pagination {
    --ux-pagination-color: #172033;
    --ux-pagination-muted-color: #667085;
    --ux-pagination-border-color: #cfd4dc;
    --ux-pagination-background: #ffffff;
    --ux-pagination-active-background: #6d28d9;
    --ux-pagination-active-color: #ffffff;
    --ux-pagination-focus-color: #7c3aed;
}
```

Dark color scheme defaults are included.

### Translations

Domain `UXPaginationBundle`; message ids are the English sentences, ten locales ship with the bundle:

```yaml
# translations/UXPaginationBundle.fr.yaml
'Showing %start%-%end% of %total%': "Affichage de %start% a %end% sur %total%"
'No items': "Aucun resultat"
```

Ids: `Showing %start%-%end% of %total%`, `Showing %start%-%end%`, `No items`, `Showing %count% item|Showing %count% items`, `Showing %count% item (last page)|Showing %count% items (last page)`, `Previous`, `Next`, `Previous page`, `Next page`, `Go to page %page%`, `Pagination`.

---

## LiveComponent Trait

`Symfony\UX\Pagination\LiveComponent\ComponentWithPaginationTrait`:

| Member | Purpose |
|--------|---------|
| `createPagination(): PaginationBuilder` | Implement it: return a configured numbered builder |
| `page` | Writable, URL-synchronized LiveProp, validated |
| `this.pagination` | The result for the current page |
| `this.paginationLinkAttributes` | Closure adding `live#action:prevent` and the page to each link |
| `goToPage(page)`, `nextPage()`, `previousPage()` | Live actions |
| `resetPage()` | Back to page 1 after a filter or sort change |
| `paginationRoute`, `paginationRouteParams` | Props to force the page route used in links |

Links point at the page route captured on the initial render, never at the internal component endpoint. `route()` in `createPagination()` wins over everything.

---

## Custom Adapters

Implement only what the source guarantees; services are autoconfigured with the `ux_pagination.adapter` tag:

| Interface | Methods |
|-----------|---------|
| `PaginationAdapterInterface` | `supports(mixed $source): bool` |
| `OffsetAdapterInterface` | `slice(mixed $source, int $offset, int $limit): array`, `count(mixed $source): int` |
| `LookaheadAdapterInterface` | `sliceWithLookahead(...)` returning `[items, hasMore]` |
| `CursorAdapterInterface` | `resolveCursorOrder(...)`, `getCursorContext(...)`, `sliceWithCursor(...)` returning a `CursorSlice` |

Namespace: `Symfony\UX\Pagination\Adapter\`. Cursor types live in `Symfony\UX\Pagination\Cursor\` (`CursorBoundary`, `CursorOrder::byFields()`, `CursorOrder::byIdentity()`, `CursorSlice`). Set a priority with `#[AsTaggedItem(priority: 100)]`; the highest-priority adapter whose `supports()` matches wins.

---

## Exceptions (`Symfony\UX\Pagination\Exception\`)

| Exception | When |
|-----------|------|
| `InvalidCursorException` | Malformed, unsigned, invalidated or overlong cursor (400) |
| `OffsetLimitExceededException` | Offset above `max_offset` (400) |
| `OutOfRangePageException` | Page past the end with `throwOnOutOfRange()` (404) |
| `UnsupportedDoctrineQueryException` | Count cannot be inferred (`GROUP BY`, `HAVING`, multiple roots) |
| `NavigationTooLargeException` | `full` navigation over its limit (developer error) |
| `InvalidArgumentException` | Invalid builder configuration |

## Console

```bash
php bin/console debug:autowiring PaginatorInterface
php bin/console debug:config ux_pagination
php bin/console debug:twig --filter=ux_pagination
```
