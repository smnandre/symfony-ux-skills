# UX Autocomplete API Reference

## Contents

- [Form Options](#form-options)
- [Attributes](#attributes)
- [Autocompleters (Without Forms)](#autocompleters-without-forms)
- [Endpoint and JSON](#endpoint-and-json)
- [Stimulus Controller](#stimulus-controller)
- [Testing](#testing)

## Form Options

Available on `ChoiceType`, `EntityType`, `EnumType` and `TextType`, and inside Ajax field classes:

| Option | Default | Description |
|--------|---------|-------------|
| `autocomplete` | `false` | Activate the Stimulus controller on the field |
| `tom_select_options` | `[]` | Tom Select options (scalars only; use JavaScript for callbacks) |
| `options_as_html` | `false` | Render option labels, or the Ajax `text` field, as HTML |
| `autocomplete_url` | `null` | Custom Ajax endpoint for a plain field |
| `loading_more_text` | `'Loading more results...'` | Translated in `AutocompleteBundle` |
| `no_results_found_text` | `'No results found'` | Translated in `AutocompleteBundle` |
| `no_more_results_text` | `'No more results'` | Translated in `AutocompleteBundle` |
| `max_options` | `null` | Options shown at once in the dropdown (50 for Ajax fields when unset) |

Ajax field classes (`BaseEntityAutocompleteType` or `AutocompleteChoiceType` parent) also take:

| Option | Default | Description |
|--------|---------|-------------|
| `searchable_fields` | `null` | Entity fields searched (all when `null`); relations such as `category.name` |
| `security` | `false` | A role string, or `fn (Security $security): bool` |
| `filter_query` | `null` | `fn (QueryBuilder $qb, string $query, EntityRepository $repository)`; incompatible with `searchable_fields` and `max_results` |
| `max_results` | `10` | Results per page from the endpoint |
| `min_characters` | `3` | Characters before searching |
| `preload` | `'focus'` | `'focus'`, `true` (on init, empty search) or `false` |
| `extra_options` | `[]` | Scalars, `null` and arrays, passed to every Ajax call |
| `preferred_choices` | | Listed first, in order, on every page and while searching. Entity fields: an array of entities (callables and property paths are ignored). Choice fields: any `ChoiceType` form |

### Tom Select Plugins

```php
'tom_select_options' => [
    'plugins' => [
        'input_autogrow',
        'dropdown_header' => ['title' => 'Select an ingredient'],
        'clear_button' => false,     // disable a plugin enabled by UX Autocomplete
        'remove_button' => false,
    ],
],
```

Plugins that need a JavaScript function as configuration must be set from JavaScript (see Extending Tom Select).

### Free Text Items

```php
->add('tags', TextType::class, [
    'autocomplete' => true,
    'tom_select_options' => [
        'create' => true,
        'createOnBlur' => true,
        'delimiter' => ',',
    ],
])
```

Submitted as one delimited string. Add suggestions with `autocomplete_url` pointing to an autocompleter.

---

## Attributes

```php
#[AsEntityAutocompleteField(alias: null, route: 'ux_autocomplete')]
#[AsAutocompleteField(alias: null, route: 'ux_autocomplete')]
```

The alias defaults to the snake_cased short class name (`FoodAutocompleteField` becomes `food_autocomplete_field`).

### Custom Route

```yaml
# config/routes/autocomplete.yaml
ux_autocomplete_admin:
    controller: Symfony\UX\Autocomplete\Controller\AutocompleteController
    path: '/admin/autocomplete/{alias}'
```

```php
#[AsAutocompleteField(route: 'ux_autocomplete_admin')]
```

Useful to put the endpoint behind a specific firewall.

---

## Autocompleters (Without Forms)

### Any Data Source: `AutocompleterInterface`

```php
use Symfony\Bundle\SecurityBundle\Security;
use Symfony\Component\DependencyInjection\Attribute\AutoconfigureTag;
use Symfony\UX\Autocomplete\AutocompleteResults;
use Symfony\UX\Autocomplete\AutocompleterInterface;

#[AutoconfigureTag('ux.autocompleter', ['alias' => 'food'])]
final class FoodAutocompleter implements AutocompleterInterface
{
    public function __construct(private readonly FoodRepository $foodRepository) {}

    public function fetchResults(string $query, int $page): AutocompleteResults
    {
        $maxResults = 10;
        $foods = $this->foodRepository->findBySearchQuery($query, $maxResults + 1, ($page - 1) * $maxResults);
        $hasNextPage = \count($foods) > $maxResults;

        $results = [];
        foreach (\array_slice($foods, 0, $maxResults) as $food) {
            $results[] = ['value' => $food->getId(), 'text' => $food->getName()];
        }

        return new AutocompleteResults($results, $hasNextPage);
    }

    public function isGranted(Security $security): bool
    {
        return $security->isGranted('ROLE_USER');
    }
}
```

`AutocompleteResults(array $results, bool $hasNextPage, array $optgroups = [])`. Implement `OptionsAwareAutocompleterInterface` (`setOptions(array $options)`) to receive `extra_options`: they arrive as `$options['extra_options']`.

### Doctrine: `EntityAutocompleterInterface`

```php
use Doctrine\ORM\EntityRepository;
use Doctrine\ORM\QueryBuilder;
use Symfony\UX\Autocomplete\EntityAutocompleterInterface;

#[AutoconfigureTag('ux.entity_autocompleter', ['alias' => 'food'])]
final class FoodAutocompleter implements EntityAutocompleterInterface
{
    public function getEntityClass(): string
    {
        return Food::class;
    }

    public function createFilteredQueryBuilder(EntityRepository $repository, string $query): QueryBuilder
    {
        return $repository->createQueryBuilder('food')
            ->andWhere('food.name LIKE :search OR food.description LIKE :search')
            ->setParameter('search', '%'.$query.'%');
    }

    public function getLabel(object $entity): string
    {
        return $entity->getName();
    }

    public function getValue(object $entity): mixed
    {
        return $entity->getId();
    }

    public function getAttributes(object $entity): array
    {
        return [];
    }

    public function isGranted(Security $security): bool
    {
        return true;
    }

    public function getGroupBy(): mixed
    {
        return null;
    }
}
```

All six methods are required by the interface. `getTranslationDomain(): string|false|null` (domain for `group_by` labels, `false` disables translation) is detected when present and will join the interface in UX 4. Implement `OptionsAwareEntityAutocompleterInterface` to receive `extra_options`.

### Excluding Already Selected Values

For multiple fields hiding selected options (Tom Select `hideSelected`, the default), the controller sends the current values in the `excluded` query parameter (skipped above 4000 characters; values after the first 500 are ignored). Field classes handle it automatically. In your own autocompleter, implement `ExcludedValuesAwareAutocompleterInterface::setExcludedValues(array $values)`, or read the parameter:

```php
$excluded = $this->requestStack->getCurrentRequest()?->query->all()['excluded'] ?? [];
$excluded = \is_array($excluded) ? array_values(array_filter($excluded, 'is_string')) : [];
if ($excluded = \array_slice($excluded, 0, 500)) {
    $qb->andWhere('o.id NOT IN (:excluded)')->setParameter('excluded', $excluded);
}
```

Excluded values are not signed: they may only narrow results. Keep strings only and cap their number.

---

## Endpoint and JSON

Route `ux_autocomplete`, path `/autocomplete/{alias}`; the search term is the `query` query parameter.

```json
{ "results": [ { "value": "1", "text": "Pizza" }, { "value": "2", "text": "Banana" } ] }
```

With option groups:

```json
{
    "results": {
        "options": [ { "value": "1", "text": "Pizza", "group_by": ["food"] } ],
        "optgroups": [ { "value": "food", "label": "food" } ]
    }
}
```

`text` is escaped in the browser unless `options_as_html` is enabled. `optgroup` labels are translated.

---

## Stimulus Controller

```twig
<select name="food" {{ stimulus_controller('symfony/ux-autocomplete/autocomplete', {
    url: path('ux_autocomplete', {alias: 'food'}),
    minCharacters: 2,
}) }}></select>
```

Values: `url`, `optionsAsHtml`, `loadingMoreText`, `noResultsFoundText`, `noMoreResultsText`, `createOptionText`, `minCharacters`, `maxOptions`, `tomSelectOptions`, `preload`, `resetOnFocus`.

Events (prefix `autocomplete:`): `pre-connect` (`detail.options`, mutable before Tom Select starts), `connect` (`detail.tomSelect`, `detail.options`), `before-reset`.

### Extending Tom Select

```javascript
// assets/controllers/custom-autocomplete_controller.js (load eagerly)
import { Controller } from '@hotwired/stimulus';

export default class extends Controller {
    initialize() {
        this._onPreConnect = this._onPreConnect.bind(this);
        this._onConnect = this._onConnect.bind(this);
    }

    connect() {
        this.element.addEventListener('autocomplete:pre-connect', this._onPreConnect);
        this.element.addEventListener('autocomplete:connect', this._onConnect);
    }

    disconnect() {
        this.element.removeEventListener('autocomplete:pre-connect', this._onPreConnect);
        this.element.removeEventListener('autocomplete:connect', this._onConnect);
    }

    _onPreConnect(event) {
        event.detail.options.onChange = (value) => { /* ... */ };
    }

    _onConnect(event) {
        // event.detail.tomSelect is the Tom Select instance
    }
}
```

```php
'attr' => ['data-controller' => 'custom-autocomplete'],
```

---

## Testing

```php
use Symfony\Component\Form\Test\TypeTestCase;
use Symfony\UX\Autocomplete\Form\AutocompleteChoiceTypeExtension;

final class FoodFormTest extends TypeTestCase
{
    protected function getTypeExtensions(): array
    {
        return [new AutocompleteChoiceTypeExtension()];
    }
}
```
