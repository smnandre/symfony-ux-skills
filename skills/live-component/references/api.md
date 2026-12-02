# LiveComponent API Reference

## Contents

- [AsLiveComponent Attribute](#aslivecomponent-attribute)
- [LiveProp](#liveprop)
- [LiveAction](#liveaction)
- [Traits](#traits)
- [Data Attributes](#data-attributes)
- [Events](#events)
- [Hooks](#hooks)
- [JavaScript API](#javascript-api)
- [Testing](#testing)
- [Lazy & Defer Loading](#lazy--defer-loading)
- [LiveResponse](#liveresponse)
- [Security](#security)

## AsLiveComponent Attribute

```php
use Symfony\UX\LiveComponent\Attribute\AsLiveComponent;

#[AsLiveComponent(
    name: 'ProductSearch',                      // Optional, defaults to class name
    template: 'components/Search.html.twig',   // Optional
    method: 'get',                             // HTTP method: 'get' or 'post'
    route: 'ux_live_component',                // Custom route
)]
final class ProductSearch
{
    use DefaultActionTrait;  // Required!
}
```

---

## LiveProp

### Options

```php
use Symfony\UX\LiveComponent\Attribute\LiveProp;

#[LiveProp(
    writable: true,                    // Allow frontend modification
    hydrateWith: 'hydrateMethod',      // Custom hydration method
    dehydrateWith: 'dehydrateMethod',  // Custom dehydration method
    url: true,                         // Sync to URL query parameter
    modifier: 'modifyMethod',          // Runtime modification
    onUpdated: 'onPropUpdated',        // Callback when value changes
)]
public string $search = '';
```

### Writable Props

```php
// Simple writable
#[LiveProp(writable: true)]
public string $query = '';

// Writable with allowed paths (for objects/arrays)
#[LiveProp(writable: ['name', 'email', 'address.city'])]
public User $user;

// All paths writable
#[LiveProp(writable: true)]
public array $filters = [];
```

### URL Mapping

```php
use Symfony\UX\LiveComponent\Metadata\UrlMapping;

// Basic URL sync
#[LiveProp(writable: true, url: true)]
public string $query = '';
// ?query=value

// Custom parameter name
#[LiveProp(writable: true, url: new UrlMapping(as: 'q'))]
public string $query = '';
// ?q=value

// Map the prop to a path segment instead of a query parameter
#[LiveProp(writable: true, url: new UrlMapping(mapPath: true))]
public string $query = '';
```

URL updates use `history.replaceState()`: each change replaces the current history entry.

### onUpdated Callback

```php
#[LiveProp(writable: true, onUpdated: 'onQueryChanged')]
public string $query = '';

public function onQueryChanged(string $previousValue): void
{
    // Called after $query changes
    $this->page = 1;  // Reset pagination
}
```

### Hydration

```php
// Entity: auto-hydrates from ID
#[LiveProp]
public ?Product $product = null;

// Custom hydration
#[LiveProp(
    hydrateWith: 'hydrateDate',
    dehydrateWith: 'dehydrateDate'
)]
public \DateTimeInterface $date;

public function hydrateDate(string $value): \DateTimeInterface
{
    return new \DateTime($value);
}

public function dehydrateDate(\DateTimeInterface $date): string
{
    return $date->format('Y-m-d');
}
```

---

## LiveAction

```php
use Symfony\UX\LiveComponent\Attribute\LiveAction;

#[LiveAction]
public function save(): void
{
    // Simple action
}

#[LiveAction]
public function delete(): Response
{
    // Can return Response for redirect
    return $this->redirectToRoute('app_list');
}
```

### LiveArg

```php
use Symfony\UX\LiveComponent\Attribute\LiveArg;

#[LiveAction]
public function updateItem(
    #[LiveArg] int $id,
    #[LiveArg('qty')] int $quantity,  // Custom param name
): void {
    // ...
}
```

Template:
```twig
<button 
    data-action="live#action"
    data-live-action-param="updateItem"
    data-live-id-param="{{ item.id }}"
    data-live-qty-param="5"
>
```

---

## Traits

### DefaultActionTrait (Required)

```php
use Symfony\UX\LiveComponent\DefaultActionTrait;

#[AsLiveComponent]
final class MyComponent
{
    use DefaultActionTrait;
}
```

Provides the `__invoke()` method for re-rendering.

### ComponentToolsTrait

```php
use Symfony\UX\LiveComponent\ComponentToolsTrait;

#[AsLiveComponent]
final class MyComponent
{
    use DefaultActionTrait;
    use ComponentToolsTrait;
    
    #[LiveAction]
    public function doSomething(): void
    {
        // Emit event to other components
        $this->emit('eventName', ['data' => 'value']);
        
        // Emit only to parent
        $this->emitUp('eventName');
        
        // Emit only to components with this name (third argument)
        $this->emit('eventName', ['data' => 'value'], 'OtherComponent');
        
        // Dispatch browser event
        $this->dispatchBrowserEvent('custom:event', ['detail' => 'data']);
    }
}
```

### ComponentWithFormTrait

```php
use Symfony\UX\LiveComponent\ComponentWithFormTrait;
use Symfony\Component\Form\FormInterface;

#[AsLiveComponent]
final class MyForm extends AbstractController
{
    use DefaultActionTrait;
    use ComponentWithFormTrait;
    
    #[LiveProp]
    public ?Entity $initialFormData = null;
    
    protected function instantiateForm(): FormInterface
    {
        return $this->createForm(EntityType::class, $this->initialFormData);
    }
    
    #[LiveAction]
    public function save(): void
    {
        $this->submitForm();  // Throws on invalid data: the form re-renders with its errors
        $entity = $this->getForm()->getData();
        // ...
    }
}
```

### ValidatableComponentTrait

```php
use Symfony\UX\LiveComponent\ValidatableComponentTrait;
use Symfony\Component\Validator\Constraints as Assert;

#[AsLiveComponent]
final class ContactForm
{
    use DefaultActionTrait;
    use ValidatableComponentTrait;
    
    #[LiveProp(writable: true)]
    #[Assert\NotBlank]
    #[Assert\Email]
    public string $email = '';
    
    #[LiveAction]
    public function submit(): void
    {
        $this->validate();  // Throws if invalid
        // Validation passed...
    }
}
```

### LiveCollectionTrait

```php
use Symfony\UX\LiveComponent\LiveCollectionTrait;

#[AsLiveComponent]
final class OrderForm extends AbstractController
{
    use DefaultActionTrait;
    use ComponentWithFormTrait;
    use LiveCollectionTrait;  // Enables add/remove for collections
}
```

---

## Data Attributes

### data-model

```twig
{# Basic binding #}
<input data-model="fieldName">

{# Modifiers #}
<input data-model="on(change)|fieldName">     {# Update on change event (blur, Enter) #}
<input data-model="norender|fieldName">       {# Update without re-render #}
<input data-model="debounce(500)|fieldName">  {# Debounce in ms #}

{# Input validation modifiers: skip the request until the value qualifies #}
<input data-model="min_length(3)|search">
<input data-model="max_length(10)|username">
<input data-model="min_value(18)|max_value(99)|age">

{# Whole form #}
<form data-model="on(change)|*">

{# Nested properties #}
<input data-model="user.email">
<input data-model="filters.category">
```

### data-action

```twig
{# Call LiveAction #}
<button data-action="live#action" data-live-action-param="save">

{# Prevent default #}
<form data-action="live#action:prevent" data-live-action-param="submit">

{# With event #}
<input data-action="keydown.enter->live#action" data-live-action-param="search">

{# Re-render only #}
<button data-action="live#$render">Refresh</button>
```

### live_action()

Renders the `data-action` and `data-live-*-param` attributes. Returns a `StimulusAttributes` object:

```twig
<button {{ live_action('save') }}>Save</button>
<button {{ live_action('delete', {id: item.id}) }}>Delete</button>
<button {{ live_action('save', {}, {debounce: 300}) }}>Save</button>

{# Spread into a Twig component tag #}
<twig:Button {{ ...live_action('save') }}>Save</twig:Button>
```

### data-loading

```twig
{# Classes #}
<div data-loading="addClass(loading)">
<div data-loading="removeClass(visible)">

{# Visibility #}
<span data-loading="show">Loading...</span>
<span data-loading="hide">Content</span>

{# Boolean attributes only (no values) #}
<button data-loading="addAttribute(disabled)">
<input data-loading="addAttribute(readonly)">
<button data-loading="removeAttribute(hidden)">

{# Scoped to action #}
<span data-loading="action(save)|show">Saving...</span>

{# Scoped to model #}
<span data-loading="model(search)|show">Searching...</span>

{# Delay before applying (bare delay or a value in ms) #}
<span data-loading="delay|show">
<span data-loading="delay(500)|show">

{# Combine: a modifier only applies to its own directive #}
<button data-loading="action(save)|addClass(opacity-50) action(save)|addAttribute(disabled)">
```

### aria-busy

The root element gets `aria-busy="true"` while a re-render or action is running. Target it in CSS (`[aria-busy="true"]`) or with Tailwind's `aria-busy:` modifier; `data-loading` stays optional.

### data-poll

```twig
{# Poll every 2s (default) #}
<div {{ attributes }} data-poll>

{# Custom delay: name $render explicitly #}
<div {{ attributes }} data-poll="delay(5000)|$render">

{# Call a LiveAction #}
<div {{ attributes }} data-poll="refresh">
<div {{ attributes }} data-poll="delay(10000)|refresh">
```

### data-live-ignore

```twig
{# Don't morph this element #}
<div data-live-ignore>
    <third-party-widget></third-party-widget>
</div>

{# Force an ignored element to re-render: change its parent's id #}
<div id="widget-{{ version }}">
    <div data-live-ignore>...</div>
</div>
```

### data-skip-morph

```twig
{# Overwrite the inner HTML instead of morphing it #}
<select data-skip-morph>
    <option>...</option>
</select>
```

### id (stable identity)

```twig
{# Stable identity for morphing list items #}
{% for item in items %}
    <div id="item-{{ item.id }}">{{ item.name }}</div>
{% endfor %}

{# Child components: the key prop becomes the id #}
{% for item in items %}
    <twig:ItemRow :item key="{{ item.id }}" />
{% endfor %}
```

---

## Events

### Component Events

```php
// Emit to all listening components
$this->emit('product:saved', ['id' => $id]);

// Emit only to parent
$this->emitUp('item:updated');

// Emit to a specific component: its name is the third argument
$this->emit('item:added', ['productId' => $id], 'Cart');

// Self emit (triggers own listener)
$this->emitSelf('refresh');
```

### Listening

```php
use Symfony\UX\LiveComponent\Attribute\LiveListener;

#[LiveListener('product:saved')]
public function onProductSaved(#[LiveArg] int $id): void
{
    // Re-renders component
}

#[LiveListener('cart:updated')]
public function refreshCart(): void
{
    // Called when event dispatched
}
```

### Browser Events

```php
// Dispatch to browser
$this->dispatchBrowserEvent('modal:close');
$this->dispatchBrowserEvent('toast:show', ['message' => 'Saved!']);
```

```twig
{# Listen in Stimulus #}
<div data-action="modal:close@window->modal#close">
```

---

## Hooks

### PreReRender

```php
use Symfony\UX\LiveComponent\Attribute\PreReRender;

#[PreReRender]
public function beforeRender(): void
{
    // Called before each re-render (not initial)
}
```

### PostHydrate

```php
use Symfony\UX\LiveComponent\Attribute\PostHydrate;

#[PostHydrate]
public function afterHydrate(): void
{
    // Called after props hydrated from request
}
```

---

## JavaScript API

Reach the component object from a Stimulus controller on (or inside) the component root:

```javascript
import { Controller } from '@hotwired/stimulus';
import { getComponent } from '@symfony/ux-live-component';

export default class extends Controller {
    async initialize() {
        this.component = await getComponent(this.element);

        this.component.on('render:finished', (component) => {
            // runs after each re-render (not the initial render)
        });
    }

    reset() {
        this.component.set('query', '');   // set a model
        this.component.action('save', { id: 42 }); // call a LiveAction
        this.component.render();           // re-render
    }
}
```

Hooks and their arguments:

| Hook | Arguments |
|------|-----------|
| `connect` / `disconnect` | `(component)` |
| `render:started` | `(html, response, controls: { shouldRender })` |
| `render:finished` | `(component)` |
| `response:error` | `(backendResponse, controls: { displayError })` |
| `loading.state:started` | `(element, request)` |
| `loading.state:finished` | `(element)` |
| `model:set` | `(model, value, component)` |

Since Symfony UX 3.6+, in TypeScript, type a callback declared outside `on()` with `ComponentHooks`:

```typescript
import type { ComponentHooks } from '@symfony/ux-live-component';

const onError: ComponentHooks['response:error'] = (backendResponse, controls) => {
    controls.displayError = false;
};
```

---

## Testing

```php
use Symfony\UX\LiveComponent\Test\InteractsWithLiveComponents;

class MyComponentTest extends KernelTestCase
{
    use InteractsWithLiveComponents;
    
    public function testSearch(): void
    {
        $component = $this->createLiveComponent(
            name: 'ProductSearch',
            data: ['query' => '']
        );
        
        // Set prop
        $component->set('query', 'laptop');
        
        // Call action
        $component->call('search');
        
        // Assert render
        $this->assertStringContainsString('laptop', $component->render());

        // Assert prop on the component object
        $this->assertSame('laptop', $component->component()->query);

        // Other helpers: emit(), submitForm(), refresh(), actingAs(), call()->response()
    }
}
```

---

## Lazy & Defer Loading

```twig
{# Load immediately after page (defer) #}
<twig:HeavyComponent loading="defer" />

{# Load when visible (lazy) #}
<twig:HeavyComponent loading="lazy" />

{# With placeholder #}
<twig:HeavyComponent loading="lazy">
    <twig:block name="loadingContent"><div class="skeleton">Loading...</div></twig:block>
</twig:HeavyComponent>
<twig:HeavyComponent loading="defer" loading-template="spinner.html.twig" />

{# Wrapper tag (default div) #}
<twig:HeavyComponent loading="defer" loading-tag="li" />

{# Function syntax #}
{{ component('HeavyComponent', {loading: 'defer', 'loading-template': 'spinner.html.twig'}) }}
```

Or define the placeholder in the component template itself (ignored when `loadingContent` or `loading-template` is set):

```twig
{# templates/components/HeavyComponent.html.twig #}
<div {{ attributes }}>...</div>

{% macro placeholder(props) %}
    <div class="skeleton"></div>
{% endmacro %}
```

---

## LiveResponse

Since Symfony UX 3.5+. Return it from a `LiveAction` or `LiveListener` called over POST; the default action and GET requests throw a `LogicException`:

| Method | Effect |
|--------|--------|
| `LiveResponse::downloadUrl(string $url)` | The browser downloads from that URL; the component re-renders. Preferred |
| `LiveResponse::downloadFile(mixed $content, ?string $filename = null, ?string $contentType = null, ?int $size = null)` | Sends the file with the response. `$content`: string (contents, never a path), `\SplFileInfo` (filename and size deduced), resource or `\Closure` (streamed) |
| `LiveResponse::remove()` | Disconnects the component and takes its root element off the page. The element carries `data-live-removing` while a CSS transition/animation runs |
| `LiveResponse::noRender()` | Since Symfony UX 3.8+. Sends back the new props and events with an empty element: the page keeps its HTML until the next render. For state the template does not show; `data-model` fields still update in the browser, and children get new props only when the parent renders |

In a batch of actions, a download does not interrupt the batch; when several actions return a `LiveResponse`, the last one wins. The render is skipped only when every action of the batch returns `noRender()`.

---

## Security

LiveComponent requests are protected against CSRF by requiring both `Accept: application/vnd.live-component+html` and `X-Requested-With: XMLHttpRequest`, combined with browser same-origin and CORS rules. The bundled Stimulus controller sends both headers. Clients calling the endpoint cross-origin must allow `X-Requested-With` in `Access-Control-Allow-Headers`, and `Access-Control-Allow-Origin` must stay restricted to your own origins. There is no `csrf` option on `#[AsLiveComponent]` anymore: these headers and the browser's same-origin rules do the job.
