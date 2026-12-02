# UX Pagination Patterns

## Contents

- [Filtered List with a Named Paginator](#filtered-list-with-a-named-paginator)
- [Turbo Frame Results](#turbo-frame-results)
- [Several Lists on One Page](#several-lists-on-one-page)
- [Page in the Route Path](#page-in-the-route-path)
- [Cursor Feed Scoped to a Tenant](#cursor-feed-scoped-to-a-tenant)
- [Lookahead Feed](#lookahead-feed)
- [Grouped Report with an Explicit Total](#grouped-report-with-an-explicit-total)
- [JSON API](#json-api)
- [External API or Search Engine](#external-api-or-search-engine)
- [Testing](#testing)

## Filtered List with a Named Paginator

```yaml
# config/packages/ux_pagination.yaml
ux_pagination:
    paginators:
        products:
            items_per_page: 12
```

```php
// src/Repository/ProductRepository.php
public function listQuery(?string $category): QueryBuilder
{
    $query = $this->createQueryBuilder('product')->orderBy('product.name', 'ASC');

    if (null !== $category && '' !== $category) {
        $query->andWhere('product.category = :category')->setParameter('category', $category);
    }

    return $query;
}
```

```php
// src/Controller/ProductController.php
public function __construct(private readonly PaginatorInterface $productsPaginator) {}

#[Route('/products', name: 'product_index')]
public function __invoke(Request $request, ProductRepository $repository): Response
{
    $category = $request->query->getString('category') ?: null;

    $products = $this->productsPaginator
        ->query($repository->listQuery($category))
        ->throwOnOutOfRange()
        ->paginate();

    return $this->render('product/index.html.twig', [
        'category' => $category,
        'products' => $products,
    ]);
}
```

```twig
<form method="get">
    <select name="category">
        <option value="">All</option>
        <option value="books" {{ category == 'books' ? 'selected' }}>Books</option>
    </select>
    <button>Filter</button>
</form>

<p>{{ products.info }}</p>
{% for product in products %}
    <article>{{ product.name }}</article>
{% else %}
    <p>No product matches this filter.</p>
{% endfor %}

{{ ux_pagination(products, show_info: false) }}
```

The `category` parameter is preserved in every link.

---

## Turbo Frame Results

```twig
<turbo-frame id="products">
    {% for product in products %}
        <article>{{ product.name }}</article>
    {% endfor %}
    {{ ux_pagination(products) }}
</turbo-frame>
```

The links are real anchors: the frame intercepts them and the target response must contain the same frame id. Add `data-turbo-action="advance"` on the frame to update the browser URL.

---

## Several Lists on One Page

```php
$orders = $paginator->query($orderQuery)
    ->pageParameter('orders_page')
    ->excludeQueryParameters('alerts_page')   // paging orders resets alerts
    ->paginate();

$alerts = $paginator->query($alertQuery)
    ->pageParameter('alerts_page')
    ->paginate();
```

---

## Page in the Route Path

```php
#[Route('/products/{page}', name: 'product_index', requirements: ['page' => '[1-9]\d*'], defaults: ['page' => 1])]
public function index(ProductRepository $repository, PaginatorInterface $paginator): Response
{
    // the "page" route attribute wins over ?page=
    $products = $paginator->query($repository->listQuery(null))->route('product_index')->paginate();

    return $this->render('product/index.html.twig', ['products' => $products]);
}
```

### With LiveComponent

Redeclare the trait's prop with path mapping, pass the initial value, and generate the same route:

```php
use Symfony\UX\LiveComponent\Metadata\UrlMapping;

#[LiveProp(writable: true, url: new UrlMapping(mapPath: true))]
public int $page = 1;

protected function createPagination(): PaginationBuilder
{
    return $this->paginator
        ->query($this->products->searchQuery($this->query))
        ->route('product_index')
        ->queryParameters(['query' => $this->query]);
}
```

```twig
<twig:ProductList :page="page" />
```

Live interactions move `/products/1` to `/products/2`, filters stay in the query string.

When the component is embedded on a page with a known route, pass it explicitly:

```twig
<twig:ProductList paginationRoute="category_products" :paginationRouteParams="{category: category.slug}" />
```

---

## Cursor Feed Scoped to a Tenant

```php
$events = $paginator
    ->cursor($repository->queryForTenant($tenant))      // no ORDER BY in the repository
    ->orderBy(['createdAt', 'id'], 'DESC')
    ->context('tenant:'.$tenant->getId())
    ->perPage(25)
    ->paginate();
```

```sql
CREATE INDEX event_tenant_cursor_idx ON event (tenant_id, created_at DESC, id DESC);
```

Index equality filters first, then the cursor columns, and run `EXPLAIN` on a boundary page as well as the first.

### DBAL

```php
$query = $connection->createQueryBuilder()
    ->select('entry.id', 'entry.created_at', 'entry.message')
    ->from('audit_entry', 'entry')
    ->andWhere('entry.tenant_id = :tenant')
    ->setParameter('tenant', $tenant->getId());

$entries = $paginator
    ->cursor($query)
    ->orderBy(['entry.created_at', 'entry.id'], 'DESC')  // DBAL appends no primary key
    ->perPage(50)
    ->paginate();
```

Select every cursor column under its unqualified name. Rows come from `fetchAllAssociative()`.

### Arrays

```php
$events = $paginator
    ->cursor($events)
    ->orderBy('id', 'ASC')
    ->context('event-feed')   // required for arrays, must stay identical over time
    ->paginate();
```

---

## Lookahead Feed

```php
$activity = $paginator
    ->query($repository->createQueryBuilder('activity')->orderBy('activity.id', 'DESC'))
    ->perPage(30)
    ->lookahead()
    ->paginate();
```

Only previous/next render. `?page=17` still works within `max_offset`.

---

## Grouped Report with an Explicit Total

```php
$rows = $paginator
    ->query($reportQuery)                                       // GROUP BY
    ->total(fn (): int => $reportRepository->countRows($filters))
    ->paginate();
```

---

## JSON API

```php
#[Route('/api/products', methods: ['GET'])]
public function __invoke(ProductRepository $repository, PaginatorInterface $paginator): JsonResponse
{
    return $this->json($paginator->paginate($repository->createQueryBuilder('product')));
}
```

Numbered output: `items`, `current_page`, `per_page`, `has_next`, `has_previous`, `total_items`, `total_pages`, `links.first|last|prev|next`. Cursor output: `items`, `per_page`, `cursor`, `next_cursor`, `previous_cursor`, `has_next`, `has_previous`, `links.prev|next`. Normalize the items yourself (arrays, DTOs or Serializer).

Custom envelope:

```php
return $this->json([
    'items' => $events->getItems(),
    'pagination' => [
        'next_cursor' => $events->getNextCursor(),
        'has_next' => $events->hasNext(),
    ],
    'links' => $events->getLinks(),
]);
```

---

## External API or Search Engine

```php
$results = $paginator
    ->fromCallbacks(
        slice: fn (int $offset, int $limit): array => $search->find($query, $offset, $limit),
        count: fn (): int => $search->count($query),
    )
    ->perPage(20)
    ->paginate();
```

For a reusable source, write an adapter:

```php
use Symfony\UX\Pagination\Adapter\OffsetAdapterInterface;

final class SearchQueryAdapter implements OffsetAdapterInterface
{
    public function supports(mixed $source): bool
    {
        return $source instanceof SearchQuery;
    }

    public function slice(mixed $source, int $offset, int $limit): array
    {
        return $source->fetch(offset: $offset, limit: $limit);
    }

    public function count(mixed $source): int
    {
        return $source->count();
    }
}
```

Then `$paginator->paginate(new SearchQuery($term))`. A remote cursor API (GraphQL connections) implements only `CursorAdapterInterface` and returns `CursorOrder::byIdentity('source:order:v1')` from `resolveCursorOrder()`, so callers omit `orderBy()`.

---

## Testing

`PaginatorFactory` builds the real paginator with deterministic test defaults, in any test framework:

```php
use PHPUnit\Framework\TestCase;
use Symfony\Component\HttpFoundation\Request;
use Symfony\UX\Pagination\Test\PaginatorFactory;

final class ProductPaginationTest extends TestCase
{
    public function testSecondPageKeepsFiltersInLinks(): void
    {
        $paginator = PaginatorFactory::create(
            request: Request::create('https://example.test/products?category=tools&page=2'),
            defaultPerPage: 10,
        );

        $page = $paginator->paginate(range(1, 25));

        self::assertSame(range(11, 20), $page->getItems());
        self::assertSame(25, $page->getTotalItems());
        self::assertSame('/products?category=tools&page=3', $page->getNextUrl());
    }
}
```

Options: `request`, `requestStack`, `urlGenerator`, `defaultPerPage`, `defaultPageParam`, `defaultCursorParam`, `defaultMaxOffset`, `cursorSecret`. Never use it to configure the production service: its cursor secret is predictable.
