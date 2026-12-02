# UX Pagination Gotchas & Debugging

## Contents

- [HTTP Outcomes](#http-outcomes)
- [Cursor Pagination](#cursor-pagination)
- [Numbered Pagination](#numbered-pagination)
- [Rendering](#rendering)
- [LiveComponent](#livecomponent)
- [Debugging](#debugging)

## HTTP Outcomes

The paginator answers with an HTTP error and leaves redirects to you:

| Condition | Status | Source |
|-----------|--------|--------|
| Malformed page (`?page=abc`, decimals, arrays) | 400 | HttpFoundation conversion |
| Page `0` or negative | 400 | One-based invariant |
| Malformed or invalidated cursor | 400 | `InvalidCursorException` |
| Offset above `max_offset` | 400 | `OffsetLimitExceededException` |
| Page past the end | 200, empty result | Default |
| Page past the end with `throwOnOutOfRange()` | 404 | `OutOfRangePageException` |
| `full` navigation above its maximum | 500 | `NavigationTooLargeException` (configuration error) |

Do not catch `InvalidCursorException` to silently restart at page one: it hides broken links and misleads API clients. Redirects or canonical URLs are application policy (controller or listener).

---

## Cursor Pagination

### Source Query Already Ordered

```php
// WRONG: cursor pagination owns ORDER BY
$query = $this->createQueryBuilder('event')->orderBy('event.createdAt', 'DESC');
$paginator->cursor($query)->orderBy(['createdAt', 'id'], 'DESC')->paginate();

// RIGHT
$query = $this->createQueryBuilder('event');
$paginator->cursor($query)->orderBy(['createdAt', 'id'], 'DESC')->paginate();
```

### Order Without a Unique Tie-Breaker

```php
// WRONG: rows sharing a timestamp can be skipped or repeated
->orderBy('createdAt', 'DESC')

// RIGHT
->orderBy(['createdAt', 'id'], 'DESC')
```

The ORM adapter appends the identifier automatically, but writing it documents the index you need. With DBAL, add it yourself.

### Mixed Directions

One direction applies to every field. Mixed directions such as `createdAt DESC, id ASC` fail: keep one direction.

### Unsupported Cursor Fields (ORM)

Cursor fields must be non-nullable mapped scalar fields of the root entity: integers, string, GUID, float, decimal, boolean, `date`, `datetime`, `datetimetz`, and Symfony `uuid` / `ulid`. Associations, unmapped aliases and nullable fields are rejected. UUIDv4 order is deterministic but arbitrary; ULIDs and UUIDv7 follow creation time.

### Cursors Suddenly Invalid

Tokens are bound to the effective order, the source context (DQL or SQL plus parameters for Doctrine) and the secret. Changing any of them invalidates existing URLs by design. Check:

- the `orderBy()` call and the source query are identical between requests;
- `kernel.secret` / `cursor.secret` is the same on every instance;
- an array source uses a constant `context()`, never one derived from its items.

### Implicit Boundaries

Doctrine filters, shards, tenants or user scopes not visible in the query parameters must go in `context()`:

```php
->context('tenant:'.$tenant->getId())
```

### Tokens Are Readable

Cursor tokens are signed, not encrypted (max 4096 bytes, 16 values). Boundary values can be decoded by clients. Order on data that is safe to expose.

### Cursor with ComponentWithPaginationTrait

The trait supports numbered pagination only (offset or lookahead). For a cursor feed in a LiveComponent, keep the cursor state in the component yourself.

---

## Numbered Pagination

### `UnsupportedDoctrineQueryException`

Counting `GROUP BY`, `HAVING` and multiple root aliases safely needs a custom count:

```php
->total(fn (): int => $repository->countRows($filters))   // or ->lookahead()
```

### `lookahead()` Combined With a Total

`lookahead()` cannot be combined with `total()` or `throwOnOutOfRange()`: the builder throws. Pick one policy.

### Slow Deep Pages

Offset and lookahead still skip rows. Raise `max_offset` only for a measured, indexed case; otherwise switch to cursor pagination. Lookahead saves the count, while the offset remains.

### Count and Slice Disagree

Keep filters and authorization scopes identical between the slice and any custom `total()` or adapter `count()`.

### Visitor-Controlled Page Size

By design, the page size comes from your code rather than `?per_page=`. If you add one, validate it against an allow-list before calling `perPage()`.

### Sort Parameter From the Request

Never pass request values as field names to `orderBy()` (or a repository `orderBy`). Map them through a fixed allow-list:

```php
$field = match ($request->query->getString('sort')) {
    'name' => 'name',
    default => 'createdAt',
};
```

---

## Rendering

### Pagination Disappears With One Page

A single page renders an empty theme, summary included. Render `{{ products.info }}` outside `ux_pagination()` if it must always show.

### Tailwind Classes Missing

Tailwind skips `vendor/` unless you add the templates as a source. Add `@source "../../vendor/symfony/ux-pagination/templates";` (Tailwind 4) or the path in `content` (Tailwind 3).

### Theme Not Found

`theme` is one complete Twig template name (`pagination/product.html.twig`, `@UXPagination/theme/bootstrap.html.twig`), never a list or an alias. Bundle overrides go in `templates/bundles/UXPaginationBundle/theme/`, extending `@!UXPagination/...`.

### Template Name From the Request

Never pass a theme name read from request data.

### Strategy-Specific Properties in a Shared Template

`pagination.totalItems` and `pagination.currentPage` do not exist on cursor results, and are `null` with lookahead. Guard them, or only use `items`, `hasNext`, `nextUrl`, `hasPrevious`, `previousUrl`, `info` in shared templates.

---

## LiveComponent

### Links Perform a Full Navigation

Real `href` values are the fallback. When it is unintended, check that LiveComponent is installed, the root has `{{ attributes }}`, the component uses `ComponentWithPaginationTrait`, and the renderer receives `link_attributes: this.paginationLinkAttributes`.

### Page Not Reset When Filtering

Call `$this->resetPage()` in the filter LiveProp's `onUpdated` hook.

### Links Point at the Component Endpoint

They should not: the trait captures the page route on the first render. If the component is first rendered elsewhere (deferred, embedded), pass `paginationRoute` or call `route()` in `createPagination()`.

---

## Debugging

```bash
php bin/console debug:autowiring PaginatorInterface
php bin/console debug:config ux_pagination
php bin/console debug:twig --filter=ux_pagination
```

The profiler shows the resolved query parameters, the generated route, and the data and count queries. Rather than the full value, log a digest of cursor tokens.
