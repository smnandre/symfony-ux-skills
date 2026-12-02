# Turbo API Reference

## Contents

- [Turbo Drive](#turbo-drive)
- [Turbo Frames](#turbo-frames)
- [Turbo Streams](#turbo-streams)
- [Symfony Helpers](#symfony-helpers)
- [Data Attributes](#data-attributes)
- [Meta Tags](#meta-tags)
- [Events](#events)
- [JavaScript API](#javascript-api)

---

## Turbo Drive

Intercepts link clicks and form submissions, replacing full page loads with AJAX requests.

### How It Works

1. User clicks link or submits form
2. Turbo makes fetch request
3. Response `<body>` replaces current `<body>`
4. `<head>` is merged (scripts/styles preserved)
5. Browser history updated

### Visit Types

| Type | Trigger | Cache | History |
|------|---------|-------|---------|
| Application | Link click, `Turbo.visit()` | Preview from cache | Push |
| Restoration | Back/Forward button | Restore from cache | Replace |

### Prefetching

Enabled by default (Turbo 8+). Links prefetch on hover.

```html
<!-- Disable prefetching globally -->
<meta name="turbo-prefetch" content="false">

<!-- Disable for specific link -->
<a href="/heavy-page" data-turbo-prefetch="false">Heavy Page</a>
```

### Preloading

```html
<!-- Preload into cache on page load -->
<a href="/dashboard" data-turbo-preload>Dashboard</a>
```

---

## Turbo Frames

### Element Attributes

| Attribute | Description |
|-----------|-------------|
| `id` | Required. Unique identifier |
| `src` | URL to load content from |
| `loading` | `eager` (default) or `lazy` |
| `disabled` | Disables frame navigation |
| `target` | Default frame target for links inside |
| `autoscroll` | Scroll frame into view after load |

### Basic Structure

```html
<turbo-frame id="[unique-id]" 
             src="[optional-url]"
             loading="[eager|lazy]"
             disabled
             target="[frame-id]"
             autoscroll>
    <!-- Content -->
</turbo-frame>
```

### Frame Loading

```html
<!-- Eager (default): loads immediately if src present -->
<turbo-frame id="sidebar" src="/sidebar"></turbo-frame>

<!-- Lazy: loads when frame enters viewport -->
<turbo-frame id="comments" src="/comments" loading="lazy">
    <p>Loading comments...</p>
</turbo-frame>
```

### Frame Targeting

```html
<!-- Link targets specific frame -->
<a href="/page" data-turbo-frame="content">Load in content frame</a>

<!-- Link breaks out to full page -->
<a href="/page" data-turbo-frame="_top">Full page navigation</a>

<!-- Frame sets default target for all links inside -->
<turbo-frame id="nav" target="main">
    <a href="/page1">Goes to main frame</a>
    <a href="/page2">Also goes to main frame</a>
</turbo-frame>
```

### Frame with URL Updates

```html
<!-- Advance: push to history -->
<turbo-frame id="products" data-turbo-action="advance">

<!-- Replace: replace current history entry -->
<turbo-frame id="filters" data-turbo-action="replace">
```

### Server Response Requirements

Response must contain a `<turbo-frame>` with matching `id`:

```html
<!-- Request to /items/1 from frame id="item_1" -->

<!-- Valid response -->
<turbo-frame id="item_1">
    <h2>Item 1</h2>
</turbo-frame>

<!-- Invalid: frame not found, shows error -->
<div>No matching frame!</div>
```

### Detecting Frame Requests

Since Symfony UX 3.1+, you can detect frame requests in a controller or in Twig.

In a controller, inject the `TurboFrame` service. `isFrameRequest()` tells whether a frame triggered the request, and `getRequestId()` returns the id of that frame (e.g. `"task_details"`):

```php
use Symfony\UX\Turbo\TurboFrame;

public function show(TurboFrame $turboFrame, Task $task): Response
{
    if ($turboFrame->isFrameRequest()) {
        // A frame-only template, which can extend the minimal frame layout (see below)
        return $this->render('task/show_frame.html.twig', ['task' => $task]);
    }

    return $this->render('task/show.html.twig', ['task' => $task]);
}
```

In Twig templates, use `turbo_is_frame_request()` and `turbo_frame_request_id()`:

```twig
{% if turbo_is_frame_request() %}
    <p>Frame ID: {{ turbo_frame_request_id() }}</p>
{% endif %}
```

### Minimal Frame Layout

A frame response can be a full page: Turbo swaps in the matching `<turbo-frame>` and discards the rest of the `<body>`, so most frame responses work as regular pages.

If rendering the full page layout for a frame is wasteful, you can skip it. But Turbo still reads the response `<head>` (e.g. `turbo_page_requires_reload()` turns the frame navigation into a full page visit), and without any layout, the template has nowhere to put it.

Since Symfony UX 3.1+, extend the minimal frame layout instead. It renders a bare HTML document whose `<head>` you can fill:

```twig
{# templates/task/edit.html.twig #}
{% extends '@Turbo/layouts/frame.html.twig' %}

{% block head %}
    {{ turbo_exempts_page_from_cache() }}
{% endblock %}

{% block body %}
    <turbo-frame id="task_{{ task.id }}">
        {{ form(form) }}
    </turbo-frame>
{% endblock %}
```

Use it only for templates rendered for frame requests: a page opened directly (e.g. on reload after `data-turbo-action="advance"`) would miss its CSS and JS, which live in the full layout. For a template served both ways:

```twig
{% extends turbo_is_frame_request() ? '@Turbo/layouts/frame.html.twig' : 'base.html.twig' %}
```

The standard `base.html.twig` has no `head` block: in a full page, the content of `{% block head %}` is not rendered unless you add that block to `base.html.twig`.

If the frame navigation is promoted to a visit (`data-turbo-action="advance"` or `"replace"`), Turbo 8 merges the response `<head>` into the page, which then loses its `<title>`, its `<meta>` and non-stylesheet `<link>` tags, and its `lang` and `dir` attributes, unless the page scripts carry `data-turbo-track="reload"` (added automatically with AssetMapper; add it yourself with Webpack Encore). Otherwise, render the full layout for the frames you promote to a visit.

---

## Turbo Streams

### Actions

| Action | Description |
|--------|-------------|
| `append` | Add content at end of target |
| `prepend` | Add content at start of target |
| `replace` | Replace entire target element |
| `update` | Replace target's innerHTML |
| `remove` | Remove target element |
| `before` | Insert content before target |
| `after` | Insert content after target |
| `refresh` | Trigger page refresh (with morphing) |

`replace` and `update` also accept an optional `method="morph"` attribute for smooth DOM morphing instead of full swap.

### Syntax

```html
<!-- Single target (by ID) -->
<turbo-stream action="[action]" target="[element-id]">
    <template>
        <!-- New content here -->
    </template>
</turbo-stream>

<!-- Multiple targets (by CSS selector) -->
<turbo-stream action="[action]" targets="[css-selector]">
    <template>
        <!-- Content applied to all matches -->
    </template>
</turbo-stream>
```

### Action Examples

```html
<!-- Append new item to list -->
<turbo-stream action="append" target="items">
    <template>
        <li id="item_42">New Item</li>
    </template>
</turbo-stream>

<!-- Update counter text -->
<turbo-stream action="update" target="item-count">
    <template>42 items</template>
</turbo-stream>

<!-- Remove deleted item -->
<turbo-stream action="remove" target="item_5"></turbo-stream>

<!-- Replace with updated version -->
<turbo-stream action="replace" target="user_card">
    <template>
        <div id="user_card">
            <h3>Updated User</h3>
        </div>
    </template>
</turbo-stream>

<!-- Replace with morphing for smooth transitions -->
<turbo-stream action="replace" method="morph" target="dashboard">
    <template>
        <div id="dashboard">Updated stats...</div>
    </template>
</turbo-stream>

<!-- Refresh page (uses morphing) -->
<turbo-stream action="refresh"></turbo-stream>
```

### Delivery Methods

**1. HTTP Response (form submission)**

```php
// Controller returns a stream response when Turbo asks for one
if (TurboBundle::STREAM_FORMAT === $request->getPreferredFormat()) {
    $request->setRequestFormat(TurboBundle::STREAM_FORMAT);

    return $this->render('item/create.stream.html.twig');
}

return $this->redirectToRoute('item_index', status: Response::HTTP_SEE_OTHER);
```

**2. Mercure (real-time)**

```twig
<twig:Turbo:Stream:From topics="topic" />
{# or #}
{{ turbo_stream_from('topic') }}
```

See [Mercure](#mercure) below for every option. A raw `<turbo-stream-source src="wss://...">` still works for a WebSocket or SSE endpoint you run yourself.

**3. Inline in Page**

```html
<!-- Streams in page are processed and removed -->
<turbo-stream action="remove" target="old-banner"></turbo-stream>
```

### Content-Type

Stream responses must have:
```
Content-Type: text/vnd.turbo-stream.html
```

Symfony sets this automatically with `TurboBundle::STREAM_FORMAT`.

---

## Symfony Helpers

### Frame Requests

| API | Returns |
|-----|---------|
| `TurboFrame::isFrameRequest()` (service) | `true` when the request comes from a Turbo Frame |
| `TurboFrame::getRequestId()` (service) | The requesting frame's `id`, or `null` |
| `turbo_is_frame_request()` (Twig) | Same as `isFrameRequest()` |
| `turbo_frame_request_id()` (Twig) | Same as `getRequestId()` |
| `@Turbo/layouts/frame.html.twig` | Minimal layout for frame responses, with `head` and `body` blocks |

### Mercure

Since Symfony UX 3.1+, `<twig:Turbo:Stream:From>` (requires `symfony/ux-twig-component`) and `turbo_stream_from()` render a `<turbo-mercure-stream-source>` custom element that subscribes to Mercure and applies incoming stream messages.

| Option | Description |
|--------|-------------|
| `topics` | Topic, entity, entity class name, or a list of them |
| `private` | Sets the Mercure authorization cookie and connects with credentials, to receive private updates; the page and the hub must share the same second-level domain, otherwise rendering throws |
| `transport` | Mercure hub to use, when several are configured |
| `subscribe` | Since Symfony UX 3.7+: extra topics granted by the authorization cookie (requires `private`). The browser keeps one cookie per hub and the last rendered page wins: list every topic the user may receive, so that other open pages keep theirs |

```twig
{# String topic #}
<twig:Turbo:Stream:From topics="chat" />

{# One entity (with #[Broadcast]) #}
{{ turbo_stream_from(task) }}

{# Every entity of a class: double the backslashes #}
<twig:Turbo:Stream:From topics="App\\Entity\\Book" />

{# Several topics #}
<twig:Turbo:Stream:From topics="{{ ['topic_a', 'topic_b'] }}" />

{# Private topic: sends credentials with the EventSource #}
<twig:Turbo:Stream:From topics="chat" private />

{# Specific Mercure hub #}
{{ turbo_stream_from('App\\Entity\\Book', transport: 'hub2') }}
```

Since Symfony UX 3.7+, HTML attributes are rendered on the custom element. With the function, pass them in `attributes` (`src` and `private` are reserved):

```twig
<twig:Turbo:Stream:From topics="chat" id="chat-stream" data-turbo-permanent />
{{ turbo_stream_from('chat', attributes: {id: 'chat-stream', 'data-controller': 'chat-status'}) }}
```

The `subscribe` option grants a private stream source more topics than the ones it listens to. It takes the same values as `topics` and requires `private`:

```twig
<twig:Turbo:Stream:From topics="chat" private :subscribe="['chat', 'news']" />
{{ turbo_stream_from('news', private: true, subscribe: ['chat', 'news']) }}
```

When the authorization cookie of a private source cannot be created for the page's domain, `turbo.mercure.ignore_cookie_domain_errors: true` renders nothing and logs a warning instead of failing.

With the Mercure protocol 1.0 (`protocol_version: '1.0'`, the MercureBundle default since 0.6), subscribing to every entity of a class uses a URL Pattern (`:id`) instead of a URI Template (`{id}`). Since Symfony UX 3.6+, `turbo_stream_from()` handles this for you.

---

## Data Attributes

### On Links and Forms

| Attribute | Values | Description |
|-----------|--------|-------------|
| `data-turbo` | `true`, `false` | Enable/disable Turbo |
| `data-turbo-frame` | frame id, `_top` | Target frame for navigation |
| `data-turbo-action` | `advance`, `replace` | History behavior |
| `data-turbo-method` | HTTP method | Change link method (use forms instead) |
| `data-turbo-stream` | (boolean) | Accept stream response |
| `data-turbo-confirm` | message | Show confirm dialog |
| `data-turbo-prefetch` | `true`, `false` | Control prefetching |
| `data-turbo-preload` | (boolean) | Preload into cache |

### On Any Element

| Attribute | Values | Description |
|-----------|--------|-------------|
| `data-turbo-permanent` | (boolean) | Persist element across navigations |
| `data-turbo-temporary` | (boolean) | Remove before caching |
| `data-turbo-cache` | `false` | Exclude from cache |

### Examples

```html
<!-- Disable Turbo -->
<a href="/external" data-turbo="false">External</a>

<!-- Custom confirm dialog -->
<a href="/delete" data-turbo-method="delete" 
   data-turbo-confirm="Are you sure?">Delete</a>

<!-- Persist element (e.g., audio player) -->
<div id="player" data-turbo-permanent>
    <audio src="..."></audio>
</div>

<!-- Don't cache this element -->
<div data-turbo-temporary>
    <p>Session-specific content</p>
</div>
```

---

## Meta Tags

Place in `<head>` to configure Turbo behavior.

```html
<!-- Force full page reload -->
<meta name="turbo-visit-control" content="reload">

<!-- Disable caching -->
<meta name="turbo-cache-control" content="no-cache">

<!-- No preview from cache -->
<meta name="turbo-cache-control" content="no-preview">

<!-- Scope Turbo to path -->
<meta name="turbo-root" content="/app">

<!-- Enable View Transitions API -->
<meta name="view-transition" content="same-origin">

<!-- Page refresh with morphing -->
<meta name="turbo-refresh-method" content="morph">

<!-- Preserve scroll on refresh -->
<meta name="turbo-refresh-scroll" content="preserve">
```

---

## Events

### Drive Events

| Event | When | Target |
|-------|------|--------|
| `turbo:click` | Link clicked | Link element |
| `turbo:before-visit` | Before visit starts | document |
| `turbo:visit` | Visit started | document |
| `turbo:before-cache` | Before page cached | document |
| `turbo:before-render` | Before rendering | document |
| `turbo:render` | After rendering | document |
| `turbo:load` | Page fully loaded | document |

### Frame Events

| Event | When | Target |
|-------|------|--------|
| `turbo:before-frame-render` | Before frame renders | turbo-frame |
| `turbo:frame-render` | After frame renders | turbo-frame |
| `turbo:frame-load` | Frame fully loaded | turbo-frame |
| `turbo:frame-missing` | Response missing frame | turbo-frame |

### Stream Events

| Event | When | Target |
|-------|------|--------|
| `turbo:before-stream-render` | Before stream action | turbo-stream |

### Form Events

| Event | When | Target |
|-------|------|--------|
| `turbo:submit-start` | Form submission started | form |
| `turbo:submit-end` | Form submission complete | form |

### Event Examples

```javascript
// Prevent navigation
document.addEventListener('turbo:before-visit', (event) => {
    if (!confirm('Leave page?')) {
        event.preventDefault();
    }
});

// Cleanup before caching
document.addEventListener('turbo:before-cache', () => {
    document.querySelectorAll('.modal').forEach(m => m.remove());
});

// Initialize after render
document.addEventListener('turbo:load', () => {
    initializeComponents();
});

// Handle missing frame
document.addEventListener('turbo:frame-missing', (event) => {
    event.preventDefault();
    event.detail.visit(event.detail.response);  // Do full page visit
});

// Modify stream before render
document.addEventListener('turbo:before-stream-render', (event) => {
    // Access the stream element
    const stream = event.target;
    // Modify or prevent
});
```

---

## JavaScript API

### Turbo.visit()

```javascript
// Basic visit
Turbo.visit('/dashboard');

// With options
Turbo.visit('/page', { 
    action: 'replace',    // 'advance' (default) or 'replace'
    frame: 'main-content' // Target frame
});
```

### Turbo.cache

```javascript
// Clear cache
Turbo.cache.clear();
```

### Turbo.session

```javascript
// Disable Drive
Turbo.session.drive = false;

// Check if Drive is enabled
if (Turbo.session.drive) { /* ... */ }
```

### Programmatic Form Submission

```javascript
// Turbo intercepts it like a click on the submit button (validation included)
formElement.requestSubmit();
```

### Turbo.renderStreamMessage()

```javascript
// Manually process stream HTML
const streamHTML = `
    <turbo-stream action="append" target="messages">
        <template><div>New message</div></template>
    </turbo-stream>
`;
Turbo.renderStreamMessage(streamHTML);
```

### Frame Methods

```javascript
const frame = document.querySelector('turbo-frame#products');

// Reload frame
frame.reload();

// Check loading state
frame.loading; // 'eager' or 'lazy'

// Get/set source
frame.src = '/new-source';

// Disable/enable
frame.disabled = true;
```
