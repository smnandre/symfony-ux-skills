# UX Map Gotchas & Debugging

## Contents

- [Map Not Showing](#map-not-showing)
- [Google Maps Issues](#google-maps-issues)
- [Markers Not Visible](#markers-not-visible)
- [LiveComponent Map Issues](#livecomponent-map-issues)
- [Event Listener Issues](#event-listener-issues)
- [Polygon Gotchas](#polygon-gotchas)
- [Circle Radius](#circle-radius)
- [Twig Component JSON Format](#twig-component-json-format)
- [Performance: Many Markers](#performance-many-markers)

## Map Not Showing

### Missing Height

The map container **must** have an explicit height. Without it, the div collapses to 0px:

```twig
{# WRONG: no height, map invisible #}
{{ ux_map(map) }}

{# RIGHT: explicit height #}
{{ ux_map(map, {style: 'height: 400px;'}) }}

{# RIGHT: via CSS class #}
{{ ux_map(map, {class: 'h-96'}) }}
```

### Missing Renderer Package

```bash
# You need the base package AND a renderer:
composer require symfony/ux-map
composer require symfony/ux-leaflet-map    # OR symfony/ux-google-map
```

The map renders once a renderer package is installed.

### Wrong DSN

```bash
# .env
# WRONG:
UX_MAP_DSN=leaflet
# RIGHT:
UX_MAP_DSN=leaflet://default

# WRONG (Google):
UX_MAP_DSN=google://default
# RIGHT (Google requires API key):
UX_MAP_DSN=google://YOUR_API_KEY@default
```

---

## Google Maps Issues

### Missing API Key

Google Maps requires a valid API key with the Maps JavaScript API enabled:

```bash
UX_MAP_DSN=google://AIzaSyB...your-key...@default
```

### Missing Map ID

Some Google Maps features (like custom styles) require a Map ID:

```php
$googleOptions = (new GoogleOptions())
    ->mapId('YOUR_MAP_ID');

$map->options($googleOptions);
```

Or set it globally:

```yaml
ux_map:
    google_maps:
        default_map_id: 'YOUR_MAP_ID'
```

---

## Markers Not Visible

### fitBoundsToMarkers Not Called

Markers outside the initial viewport stay hidden until the user pans: fit the bounds to them.

```php
// WRONG: center is in Paris, marker is in London, zoom too high
$map = (new Map())
    ->center(new Point(48.8566, 2.3522))
    ->zoom(15);
$map->addMarker(new Marker(position: new Point(51.5074, -0.1278)));

// RIGHT: auto-fit to show all markers
$map = (new Map())
    ->center(new Point(48.8566, 2.3522))
    ->zoom(12)
    ->fitBoundsToMarkers();  // Adjusts viewport to show all markers
```

If there are **zero markers**, `fitBoundsToMarkers()` has no effect: the map falls back to the `center` and `zoom` values. Always set both as defaults.

### Wrong Coordinate Order

```php
// WRONG: longitude first
new Point(2.3522, 48.8566);

// RIGHT: latitude first, then longitude
new Point(48.8566, 2.3522);
```

`Point` takes `(latitude, longitude)`: the same order as Google Maps, but opposite of GeoJSON.

---

## LiveComponent Map Issues

### Missing ComponentWithMapTrait

```php
// WRONG: no map trait
#[AsLiveComponent]
final class MapComponent
{
    use DefaultActionTrait;

    public function getMap(): Map { ... }  // Won't work reactively
}

// RIGHT: use the trait
#[AsLiveComponent]
final class MapComponent
{
    use DefaultActionTrait;
    use ComponentWithMapTrait;

    protected function instantiateMap(): Map { ... }
}
```

### Missing instantiateMap() Method

The trait requires implementing `instantiateMap()`:

```php
// WRONG: method name
protected function createMap(): Map { ... }

// RIGHT: exact method name
protected function instantiateMap(): Map { ... }
```

### Template Rendering

```twig
{# WRONG: using a variable #}
{{ ux_map(map, {style: 'height: 400px;'}) }}

{# RIGHT: using this.map (from the trait) #}
{{ ux_map(this.map, {style: 'height: 400px;'}) }}
```

---

## Event Listener Issues

### Event Not Firing

Not on `document` or `window`: events are dispatched on the map's container element.

```javascript
// WRONG: listening on document
document.addEventListener('ux:map:connect', handler);

// RIGHT: listening on the map element
this.element.addEventListener('ux:map:connect', handler);
```

### Accessing the Native Map Object

```javascript
this.element.addEventListener('ux:map:connect', (event) => {
    const { map } = event.detail;

    // `map` is the native Leaflet L.Map or Google Maps google.maps.Map instance
    // You can call any native API method on it
    map.setZoom(15);  // Leaflet
    map.setZoom(15);  // Google Maps (same API for this method)
});
```

### Cleaning Up Event Listeners

```javascript
export default class extends Controller {
    connect() {
        this._boundOnConnect = this._onConnect.bind(this);
        this.element.addEventListener('ux:map:connect', this._boundOnConnect);
    }

    disconnect() {
        this.element.removeEventListener('ux:map:connect', this._boundOnConnect);
    }

    _onConnect(event) {
        // ...
    }
}
```

---

## Polygon Gotchas

### Unclosed Polygons

Polygons are automatically closed (the last point connects to the first). You do NOT need to repeat the first point:

```php
// RIGHT: 3 points, polygon auto-closes
new Polygon(points: [
    new Point(48.87, 2.33),
    new Point(48.87, 2.37),
    new Point(48.84, 2.35),
]);

// ALSO FINE: but redundant
new Polygon(points: [
    new Point(48.87, 2.33),
    new Point(48.87, 2.37),
    new Point(48.84, 2.35),
    new Point(48.87, 2.33),  // Unnecessary
]);
```

### Minimum Points

Polygons require at least 3 points. Polylines require at least 2 points.

---

## Circle Radius

Neither pixels nor degrees: the radius is in **meters**.

```php
// 500 meters
new Circle(center: new Point(48.8566, 2.3522), radius: 500);

// 1 km
new Circle(center: new Point(48.8566, 2.3522), radius: 1000);

// 10 km
new Circle(center: new Point(48.8566, 2.3522), radius: 10000);
```

---

## Twig Component JSON Format

When using the `<twig:ux:map>` component, markers and other data must be valid JSON:

```html
{# WRONG: single quotes in JSON #}
<twig:ux:map :markers="[{'position': [48.85, 2.35]}]" />

{# RIGHT: proper JSON with double quotes #}
<twig:ux:map :markers='[{"position": [48.85, 2.35]}]' />
```

Note the outer quotes are single `'...'` so that JSON double quotes work inside.

---

## Performance: Many Markers

For maps with hundreds of markers, consider:

1. **Server-side clustering**: group nearby markers in PHP before sending
2. **Loading markers via AJAX**: use a Stimulus controller to fetch markers based on viewport
3. **LiveComponent with pagination**: load a subset based on the visible area

The default approach sends all markers as JSON in the HTML, which works well up to ~200-300 markers.
