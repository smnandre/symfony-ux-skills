# Turbo Gotchas & Debugging

Common pitfalls and solutions when working with Turbo.

## Contents

- [Frame Matching Issues](#frame-matching-issues)
- [Caching Problems](#caching-problems)
- [Form Submission Issues](#form-submission-issues)
- [JavaScript Initialization](#javascript-initialization)
- [Stream Issues](#stream-issues)
- [URL and History Issues](#url-and-history-issues)
- [Lazy Loading Gotchas](#lazy-loading-gotchas)
- [Performance Tips](#performance-tips)
- [Debugging](#debugging)
- [Mercure Issues](#mercure-issues)

---

## Frame Matching Issues

### Missing Frame in Response

```html
<!-- Request from frame id="products" -->
<!-- Response MUST contain matching frame -->

<!-- WRONG: Error: frame not found -->
<div>Product details...</div>

<!-- RIGHT -->
<turbo-frame id="products">
    Product details...
</turbo-frame>
```

### Handle Missing Frame Gracefully

```javascript
document.addEventListener('turbo:frame-missing', (event) => {
    // Option 1: Do full page visit
    event.preventDefault();
    event.detail.visit(event.detail.response);
    
    // Option 2: Show error message
    // event.target.innerHTML = '<p>Content not available</p>';
});
```

### Frame ID Uniqueness

```html
<!-- WRONG: Duplicate IDs cause issues -->
<turbo-frame id="item">Item 1</turbo-frame>
<turbo-frame id="item">Item 2</turbo-frame>

<!-- RIGHT: Use unique IDs -->
<turbo-frame id="item_1">Item 1</turbo-frame>
<turbo-frame id="item_2">Item 2</turbo-frame>
```

---

## Caching Problems

### Stale Content After Navigation

```javascript
// Clean up dynamic content before caching
document.addEventListener('turbo:before-cache', () => {
    // Remove modals
    document.querySelectorAll('.modal').forEach(m => m.remove());
    
    // Reset forms
    document.querySelectorAll('form').forEach(f => f.reset());
    
    // Close dropdowns
    document.querySelectorAll('.dropdown.open').forEach(d => {
        d.classList.remove('open');
    });
});
```

### Exclude Elements from Cache

```html
<!-- Element removed before caching -->
<div data-turbo-temporary>
    Flash message that shouldn't persist
</div>

<!-- Disable caching for page -->
<meta name="turbo-cache-control" content="no-cache">
```

### Persist Elements Across Navigation

```html
<!-- Audio player survives navigation -->
<div id="audio-player" data-turbo-permanent>
    <audio src="..."></audio>
</div>
```

Note: `data-turbo-permanent` requires stable `id` attribute.

---

## Form Submission Issues

### Form Not Submitting via Turbo

```html
<!-- WRONG: External action bypasses Turbo by default -->
<form action="https://external.com/submit">

<!-- RIGHT: Force Turbo (if needed) -->
<form action="https://external.com/submit" data-turbo="true">

<!-- Or explicitly disable -->
<form action="https://external.com/submit" data-turbo="false">
```

### Redirect After Form Submission

```php
// WRONG: returns redirect to frame, breaks
return $this->redirectToRoute('list');

// RIGHT: For frame submissions, return frame content
// or use 303 redirect (Turbo follows it)
return $this->redirectToRoute('list', [], Response::HTTP_SEE_OTHER);
```

### Stream Response for Non-GET Forms

Turbo automatically expects stream responses for POST/PUT/DELETE forms. When the response is a regular page:

```php
// Standard HTML response (redirect or render)
return $this->redirectToRoute('list', [], 303);

// Or explicitly render HTML
return $this->render('form/success.html.twig');
```

### Validation Errors in Frames

```php
public function create(Request $request): Response
{
    $form = $this->createForm(ItemType::class);
    $form->handleRequest($request);
    
    if ($form->isSubmitted() && $form->isValid()) {
        // ... save
        return $this->redirectToRoute('items', [], 303);
    }
    
    // Return 422 for validation errors (Turbo re-renders form)
    return $this->render('item/_form.html.twig', [
        'form' => $form,
    ], new Response(null, $form->isSubmitted() ? 422 : 200));
}
```

---

## JavaScript Initialization

### Scripts Not Running After Navigation

Turbo doesn't re-execute `<script>` tags in body. Use events:

```javascript
// WRONG: Only runs on first page load
document.addEventListener('DOMContentLoaded', () => {
    initializeWidgets();
});

// RIGHT: Runs after every Turbo navigation
document.addEventListener('turbo:load', () => {
    initializeWidgets();
});

// RIGHT: Even better: use Stimulus
// Controllers automatically connect/disconnect
```

### Third-Party Libraries

```javascript
// Initialize on load, cleanup on cache
document.addEventListener('turbo:load', () => {
    window.datepickers = document.querySelectorAll('.datepicker');
    window.datepickers.forEach(el => new Datepicker(el));
});

document.addEventListener('turbo:before-cache', () => {
    window.datepickers?.forEach(el => el._datepicker?.destroy());
});
```

### Stimulus Integration (Recommended)

```javascript
// assets/controllers/datepicker_controller.js
import { Controller } from '@hotwired/stimulus';
import Datepicker from 'datepicker';

export default class extends Controller {
    connect() {
        this.datepicker = new Datepicker(this.element);
    }
    
    disconnect() {
        this.datepicker.destroy();
    }
}
```

```html
<input type="text" data-controller="datepicker">
```

---

## Stream Issues

### Stream Not Processing

Check Content-Type header:

```php
// Must be: text/vnd.turbo-stream.html
$request->setRequestFormat(TurboBundle::STREAM_FORMAT);
```

### Target Not Found

```html
<!-- WRONG: Target doesn't exist -->
<turbo-stream action="append" target="nonexistent">
    <template>Content</template>
</turbo-stream>

<!-- Verify target exists in DOM -->
<div id="messages">...</div>
<turbo-stream action="append" target="messages">
```

### Multiple Streams in Response

```twig
{# RIGHT: Multiple streams work fine #}
<turbo-stream action="append" target="items">
    <template>...</template>
</turbo-stream>

<turbo-stream action="update" target="count">
    <template>42</template>
</turbo-stream>

<turbo-stream action="remove" target="empty-state">
</turbo-stream>
```

---

## URL and History Issues

### Frame Navigation Not Updating URL

```html
<!-- Add data-turbo-action to update browser URL -->
<turbo-frame id="products" data-turbo-action="advance">
```

### Wrong URL After Form Submission

```php
// Use 303 See Other for POST redirects
return $this->redirectToRoute('items', [], Response::HTTP_SEE_OTHER);
```

### Back Button Shows Stale Data

```javascript
// Force fresh fetch on restoration visits
document.addEventListener('turbo:before-render', (event) => {
    if (event.detail.isPreview) {
        // This is a cached preview, fresh content follows
    }
});
```

---

## Lazy Loading Gotchas

### Lazy Frame Not Loading

```html
<!-- Frame must be in viewport to trigger -->
<turbo-frame id="comments" src="/comments" loading="lazy">
    <p>Loading...</p>
</turbo-frame>

<!-- If frame is hidden, it won't load -->
<div style="display: none">
    <turbo-frame id="hidden" src="/data" loading="lazy">
        <!-- Never loads! -->
    </turbo-frame>
</div>
```

### Lazy Frames with Turbo Drive

Known issue: lazy frames may not load after Turbo Drive navigation if they weren't on the first page.

Workaround:
```html
<!-- Use eager loading for critical content -->
<turbo-frame id="nav" src="/nav" loading="eager">
```

---

## Performance Tips

### Avoid Large Stream Responses

```twig
{# WRONG: Sending entire list #}
<turbo-stream action="replace" target="items">
    <template>
        {% for item in all_items %}
            {{ include('item/_item.html.twig') }}
        {% endfor %}
    </template>
</turbo-stream>

{# RIGHT: Send only the new item #}
<turbo-stream action="append" target="items">
    <template>
        {{ include('item/_item.html.twig', {item: new_item}) }}
    </template>
</turbo-stream>
```

### Preload Critical Pages

```html
<a href="/dashboard" data-turbo-preload>Dashboard</a>
```

### Disable Prefetch for Heavy Pages

```html
<a href="/reports" data-turbo-prefetch="false">Heavy Report</a>
```

---

## Debugging

### Enable Turbo Debug Mode

```javascript
// In browser console
Turbo.session.drive  // Check if Drive is enabled

// Log all Turbo events
['click', 'before-visit', 'visit', 'before-cache', 'before-render', 
 'render', 'load', 'frame-load', 'frame-render'].forEach(name => {
    document.addEventListener(`turbo:${name}`, (e) => {
        console.log(`turbo:${name}`, e);
    });
});
```

### Check Frame State

```javascript
const frame = document.querySelector('turbo-frame#products');
console.log({
    id: frame.id,
    src: frame.src,
    loading: frame.loading,
    disabled: frame.disabled,
    complete: frame.complete
});
```

### Network Tab

1. Open DevTools Network tab
2. Filter by "Fetch/XHR"
3. Check request headers for `Turbo-Frame`
4. Check response Content-Type for streams

### Common Console Errors

| Error | Cause |
|-------|-------|
| "Response has no matching frame" | Response missing `<turbo-frame id="...">` |
| "Form responses must redirect" | POST without redirect or stream |
| Stream not processing | Wrong Content-Type header |

---

## Mercure Issues

### Connection Not Established

```twig
{# Renders a <turbo-mercure-stream-source> connected to the hub's public URL #}
<twig:Turbo:Stream:From topics="App\\Entity\\Message" />
```

Check the hub's public URL (`MERCURE_PUBLIC_URL`) and the browser console for SSE errors.

### Broadcasts Not Received

```php
// src/Entity/Message.php
namespace App\Entity;

use Symfony\UX\Turbo\Attribute\Broadcast;

// Without `topics`, #[Broadcast] publishes to a topic derived from the entity class and id
#[Broadcast]
class Message { }
```

```twig
{# WRONG: arbitrary topic: does not match the #[Broadcast] topic #}
<twig:Turbo:Stream:From topics="chat" />

{# WRONG: single backslashes: Twig 3 drops them, the topic becomes "AppEntityMessage" #}
<twig:Turbo:Stream:From topics="App\Entity\Message" />

{# RIGHT: class name with doubled backslashes #}
<twig:Turbo:Stream:From topics="App\\Entity\\Message" />
```

With an unknown class, wrong case or leading backslash, the topic silently stops matching: write the exact class name.

Also check that the Mercure hub is running, and that the class is a Doctrine entity: only entities flushed by Doctrine are broadcast. If nothing changes in the page, check that the stream targets exist in the DOM (`message_{{ id }}` ↔ `id="message_{{ message.id }}"`): Turbo ignores actions on missing elements. A missing broadcast template or block does not fail silently: it throws when the entity is flushed.

### `turbo_stream_listen()` Is Deprecated

```twig
{# WRONG: deprecated since Symfony UX 3.1; since Symfony UX 3.6, throws on a Mercure protocol 1.0 hub (the MercureBundle 0.6+ default) #}
{{ turbo_stream_listen('App\\Entity\\Message') }}

{# RIGHT: the component #}
<twig:Turbo:Stream:From topics="App\\Entity\\Message" />
```

### Private Stream Fails on Another Domain

A private source needs an authorization cookie for the page's domain. Rendering fails when that cookie cannot be created, unless you opt out: Set `turbo.mercure.ignore_cookie_domain_errors: true` to render nothing and log a warning instead.

### Stream Source Placement

```twig
{# WRONG: in <head>, persists across navigation and duplicates #}
<head>
    <twig:Turbo:Stream:From topics="chat" />
</head>

{# RIGHT: in <body>, properly managed #}
<body>
    <twig:Turbo:Stream:From topics="chat" />
</body>
```

### Keeping the Connection Across Pages

Each page opens its own connection to the hub. Since Symfony UX 3.7+, keep it open across Turbo Drive visits with an `id` and `data-turbo-permanent`:

```twig
<twig:Turbo:Stream:From topics="chat" id="chat-stream" data-turbo-permanent />
```

Render it inside `<body>` on every page (e.g. in `base.html.twig`). Turbo matches permanent elements by `id` only: derive it from the topics and the `private` option (e.g. `private-chat-stream`), otherwise a page that listens to other topics, or that is not private, keeps the connection of the previous page. Keep the `id` a valid CSS identifier (letters, digits, `-` and `_`, not starting with a digit): Turbo uses it in a selector.
