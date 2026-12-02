# LiveComponent Gotchas & Debugging

Common pitfalls and solutions.

## Contents

- [Props Not Persisting](#props-not-persisting)
- [Missing DefaultActionTrait](#missing-defaultactiontrait)
- [Missing attributes in Template](#missing-attributes-in-template)
- [data-model Binding Issues](#data-model-binding-issues)
- [Action Errors](#action-errors)
- [Form Issues](#form-issues)
- [Hydration Errors](#hydration-errors)
- [Performance Issues](#performance-issues)
- [DOM Preservation](#dom-preservation)
- [Event Issues](#event-issues)
- [URL Sync Issues](#url-sync-issues)
- [Debugging](#debugging)
- [Requests and Security](#requests-and-security)

---

## Props Not Persisting

### Non-LiveProp Values Reset

```php
// WRONG: Regular property - resets on every re-render
public string $query = '';

// RIGHT: LiveProp - persists between re-renders
#[LiveProp]
public string $query = '';
```

### Props Must Be Writable for data-model

```php
// WRONG: Not writable - data-model won't work
#[LiveProp]
public string $search = '';

// RIGHT: Writable - data-model works
#[LiveProp(writable: true)]
public string $search = '';
```

### Object Props Need Hydration

```php
// WRONG: Complex objects can't auto-hydrate
#[LiveProp]
public ComplexDTO $data;

// RIGHT: Entity with ID - auto-hydrates
#[LiveProp]
public Product $product;

// RIGHT: Custom hydration for DTOs
#[LiveProp(hydrateWith: 'hydrateData', dehydrateWith: 'dehydrateData')]
public ComplexDTO $data;
```

---

## Missing DefaultActionTrait

```php
// WRONG: Won't work - missing trait
#[AsLiveComponent]
final class MyComponent
{
}

// RIGHT: Must include DefaultActionTrait
#[AsLiveComponent]
final class MyComponent
{
    use DefaultActionTrait;
}
```

---

## Missing attributes in Template

```twig
{# WRONG: Component won't work - missing attributes #}
<div>
    Content
</div>

{# RIGHT: Root element must have {{ attributes }} #}
<div {{ attributes }}>
    Content
</div>
```

---

## data-model Binding Issues

### Wrong Element for Binding

```twig
{# WRONG: data-model on non-input element #}
<div data-model="query">...</div>

{# RIGHT: data-model on input/select/textarea #}
<input data-model="query">
<select data-model="category">
<textarea data-model="content">
```

### Nested Property Access

```php
#[LiveProp(writable: ['email', 'name'])]
public User $user;
```

```twig
{# RIGHT: Access nested properties #}
<input data-model="user.email">
<input data-model="user.name">

{# WRONG: Property not in writable list #}
<input data-model="user.password">
```

### Checkbox/Radio Binding

```twig
{# Checkbox needs value or boolean prop #}
<input type="checkbox" data-model="enabled">

{# Multiple checkboxes to array #}
<input type="checkbox" data-model="selectedIds" value="1">
<input type="checkbox" data-model="selectedIds" value="2">
```

---

## Action Errors

### Action Not Found

```php
// WRONG: Missing LiveAction attribute
public function save(): void { }

// RIGHT: Must have LiveAction attribute
#[LiveAction]
public function save(): void { }
```

### Wrong Parameter Name

```twig
{# Template #}
<button 
    data-action="live#action"
    data-live-action-param="delete"
    data-live-id-param="{{ id }}"  {# param name: id #}
>
```

```php
// WRONG: Param name mismatch
#[LiveAction]
public function delete(#[LiveArg] int $itemId): void { }

// RIGHT: Matching param name
#[LiveAction]
public function delete(#[LiveArg] int $id): void { }

// RIGHT: Or specify custom name
#[LiveAction]
public function delete(#[LiveArg('id')] int $itemId): void { }
```

---

## Form Issues

### Form Not Validating

```php
// WRONG: Form not submitted
#[LiveAction]
public function save(): void
{
    $data = $this->getForm()->getData();  // Not validated!
}

// RIGHT: Submit form first
#[LiveAction]
public function save(): void
{
    $this->submitForm();  // Throws on invalid data: the form re-renders with its errors
    $data = $this->getForm()->getData();
}
```

`submitForm()` throws an `UnprocessableEntityHttpException` when the data is invalid; LiveComponent catches it and re-renders the form with its errors. The code after `submitForm()` runs only for valid data.

### Password Field Emptied on Re-render

`PasswordType` never refills its input after a submit, so each re-render blanks the password the user typed.

```php
// WRONG: the password input empties on every re-render
$builder->add('plainPassword', PasswordType::class);

// RIGHT: keep the typed value across re-renders
$builder->add('plainPassword', PasswordType::class, [
    'always_empty' => false,
]);
```

### initialFormData Type Mismatch

```php
// WRONG type for initialFormData
#[LiveProp]
public ?array $initialFormData = null;

// RIGHT: Match form's data_class
#[LiveProp]
public ?User $initialFormData = null;
```

### Form Re-creation Issues

```php
protected function instantiateForm(): FormInterface
{
    // WRONG: Creating form with data from prop that changes
    return $this->createForm(UserType::class, $this->user);
    
    // RIGHT: Use initialFormData for initial state
    return $this->createForm(UserType::class, $this->initialFormData);
}
```

---

## Hydration Errors

### Entity Not Found

```php
#[LiveProp]
public Product $product;  // WRONG: If product deleted, hydration fails
```

Solution: Make nullable or handle in mount:

```php
#[LiveProp]
public ?Product $product = null;

public function mount(?Product $product): void
{
    $this->product = $product;
}
```

### Collection Hydration

```php
// WRONG: untyped array, the entities cannot be hydrated back
#[LiveProp]
public array $products = [];

// RIGHT: a PHPDoc type lets LiveComponent dehydrate each entity to its id
/** @var Product[] */
#[LiveProp]
public array $products = [];
```

The PHPDoc is read by `phpdocumentor/reflection-docblock`: run `composer require phpdocumentor/reflection-docblock` if it is missing. For large collections, store the ids in a `LiveProp` and load the entities in a getter.

---

## Performance Issues

### Too Many Re-renders

```twig
{# Default: a request after each pause in typing (150 ms debounce) #}
<input data-model="search">

{# RIGHT: Debounce to reduce requests #}
<input data-model="debounce(300)|search">

{# RIGHT: Only update on the change event (blur or Enter) #}
<input data-model="on(change)|search">
```

### Heavy Computed Properties

```php
// WRONG: Expensive query on every render
public function getProducts(): array
{
    return $this->repository->findWithComplexQuery();
}

// RIGHT: Use computed caching
```

```twig
{# Computed is cached within single render #}
{% for product in computed.products %}
```

### Large DOM Updates

```twig
{# WRONG: Large list without stable IDs #}
{% for item in items %}
    <div>{{ item.name }}</div>
{% endfor %}

{# RIGHT: Add a stable id for efficient morphing #}
{% for item in items %}
    <div id="item-{{ item.id }}">{{ item.name }}</div>
{% endfor %}
```

---

## DOM Preservation

### Third-Party Widgets Destroyed

```twig
{# WRONG: Widget re-initialized on every render #}
<select class="select2">

{# RIGHT: Prevent morphing #}
<div data-live-ignore>
    <select class="select2">
</div>
```

### User Input Lost

```twig
{# WRONG: Value only lives in the browser, a server render can reset it #}
<input type="text" name="temp">

{# RIGHT: Bind it to a writable LiveProp so the server knows the value #}
<input type="text" data-model="temp">

{# RIGHT: Or tell the morph to leave the element alone #}
<input type="text" name="temp" data-live-ignore>
```

---

## Event Issues

### Event Not Received

```php
// Child emits
$this->emit('item:saved', ['id' => 1]);

// WRONG: Parent listener method name mismatch
#[LiveListener('itemSaved')]  // Wrong event name
public function onItemSaved(): void { }

// RIGHT: Exact event name match
#[LiveListener('item:saved')]
public function onItemSaved(#[LiveArg] int $id): void { }
```

### emitUp vs emit

```php
// emit - broadcasts to all listeners
$this->emit('event');

// emitUp - only to parent components
$this->emitUp('event');

// to a specific component: pass its name as the third argument
$this->emit('event', [], 'ComponentName');
```

---

## URL Sync Issues

### URL Not Updating

```php
// The URL follows the prop either way; writable lets a data-model input change it
#[LiveProp(url: true)]
public string $page = '1';

#[LiveProp(writable: true, url: true)]
public string $query = '';
```

When the URL never changes, check that the prop actually changes: a read-only prop changes only from a `LiveAction`.

### Back Button Skips Prop Changes

URL updates use `history.replaceState()`, so each change replaces the current entry. To get a history entry per state, link to the URL (or navigate with Turbo) instead of relying on the prop sync.

---

## Debugging

### Enable Debug Mode

Check browser console for LiveComponent logs.

### Inspect Component State

```twig
{# Debug: dump the component object and its props #}
{{ dump(this) }}
```

### Network Tab

1. Open DevTools → Network
2. Filter by Fetch/XHR
3. Look for requests to `/_components/`
4. Check request payload for props
5. Check response for HTML

### Common Errors

| Error | Cause |
|-------|-------|
| "Component not found" | Missing `#[AsLiveComponent]` or not in configured namespace |
| "Checksum mismatch" | LiveProp changed without being writable |
| "Cannot hydrate" | Entity deleted or custom type without hydrator |
| "Action not found" | Missing `#[LiveAction]` attribute |

### Test in Isolation

```php
use Symfony\UX\LiveComponent\Test\InteractsWithLiveComponents;

public function testComponent(): void
{
    $component = $this->createLiveComponent('MyComponent', [
        'initialProp' => 'value'
    ]);
    
    // Debug
    dump($component->render());
    dump($component->component()->propName);
}
```

---

## Requests and Security

### `csrf` Option Removed

```php
// WRONG: the argument no longer exists
#[AsLiveComponent(csrf: false)]

// RIGHT: protection comes from same-origin/CORS rules and request headers
#[AsLiveComponent]
```

### Custom Clients Are Rejected

LiveComponent requests must send both `Accept: application/vnd.live-component+html` and `X-Requested-With: XMLHttpRequest`. The bundled Stimulus controller does this. A custom client (or a cross-origin caller) must send both, and cross-origin setups must list `X-Requested-With` in `Access-Control-Allow-Headers`. Keep `Access-Control-Allow-Origin` restricted to your own origins.

### Old Pages Fail After a Deploy

The request checksum changed in the 3.x security fixes. A page rendered before the upgrade sends props signed the old way and must be reloaded.

### `LiveResponse` Throws

`LiveResponse` is only accepted from a `LiveAction` or `LiveListener` over POST. Returning it from the default action (which runs on every re-render, including `data-poll`) or from a GET request throws, and so does combining it with a redirect.

### `noRender()` Keeps the Old HTML

Since Symfony UX 3.8+, `LiveResponse::noRender()` skips the template. A prop shown in the template keeps its old value on the page.

```php
// WRONG: {{ count }} still shows the old value
#[LiveAction]
public function increment(): LiveResponse
{
    ++$this->count;

    return LiveResponse::noRender();
}

// RIGHT: let the component re-render when the template shows the change
#[LiveAction]
public function increment(): void
{
    ++$this->count;
}
```
