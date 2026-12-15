# Push! – Bootstrap Offcanvas Push

A responsive off-canvas sidebar plugin for **Bootstrap 3** and jQuery. A sidebar slides in from the left or right and pushes the whole page (and any fixed elements, like a top navbar) aside, instead of covering it. It follows Bootstrap's own plugin conventions: data attributes, a jQuery API and namespaced events.

![Left sidebar open, pushing the page](docs/screenshots/sidebar-open.png)

- **Status:** finished, not maintained (v1.0, February–March 2017)
- **Demo and docs:** open `index.html`; it is the plugin's documentation page with live left, right and navbar examples

## Features

- Left and right sidebars, toggled from any button or link with `data-toggle="push"`
- Pushes the page canvas **and every `position: fixed` element** (except the sidebar) by the same distance, so fixed navbars move with the page
- CSS3 `transform` transitions with a configurable easing and duration; falls back to `left` positioning in browsers without CSS transitions
- Optional modal-style overlay; clicking the page closes the sidebar
- Optional Escape-key closing
- Scroll lock while open, including a `touchmove` block for touch devices (where `overflow: hidden` alone is ignored)
- `noConflict()` support, like Bootstrap's own plugins

## Tech stack

| | |
|---|---|
| Language | JavaScript (ES5, jQuery plugin pattern), CSS |
| Depends on | jQuery, Bootstrap 3 (`transition.js` for `emulateTransitionEnd`, `.hidden`, `.modal-backdrop`) |
| Plugin files | `assets/js/push.js`, `assets/css/push.css` |
| Bundled for the demo | Bootstrap 3.3.7 CSS/JS, Glyphicons, jQuery, `docs.css`/`docs.js` |

## Usage

Include jQuery, Bootstrap, then the plugin:

```html
<link href="assets/css/bootstrap.min.css" rel="stylesheet">
<link href="assets/css/push.css" rel="stylesheet">
…
<script src="assets/js/jquery.min.js"></script>
<script src="assets/js/bootstrap.min.js"></script>
<script src="assets/js/push.js"></script>
```

Mark up a sidebar, a toggle and the page canvas:

```html
<!-- Sidebar (starts hidden) -->
<nav class="push-sidebar hidden" id="sidebar-left">…</nav>

<!-- Toggle -->
<button type="button" class="push-toggle" data-toggle="push" data-target="#sidebar-left">
  <span class="glyphicon glyphicon-menu-hamburger"></span>
  <span class="sr-only">Toggle navigation</span>
</button>

<!-- Everything else on the page -->
<section class="canvas" id="canvas">…</section>
```

For a right sidebar add `push-sidebar-right` (and `push-toggle-right` on a standalone button) and push the other way with `data-distance="-250"`.

From JavaScript:

```js
$('#sidebar-left').push({ duration: 500 }); // initialise with options
$('#sidebar-left').push('toggle');          // or 'open' / 'close'
```

### Options

Set as data attributes (`data-duration="500"`) or as an object.

| Option | Type | Default | Description |
|---|---|---|---|
| `easing` | string | `cubic-bezier(.2,.7,.5,1)` | Transition easing |
| `duration` | integer | `300` | Open/close time in ms |
| `distance` | integer | `250` | How far the page is pushed, in px (negative for a right sidebar) |
| `antiScroll` | boolean | `true` | Lock page scrolling while open |
| `keyboard` | boolean | `true` | Close with Escape |
| `overlay` | boolean | `true` | Add a backdrop over the page |
| `canvas` | string | `#canvas` | Selector of the element that holds the page content |
| `delay` | integer | `0` | Declared in the defaults but not used by the code |

### Events

Triggered on the canvas element: `open.bs.push`, `opened.bs.push`, `close.bs.push`, `closed.bs.push`.

## Project structure

```
index.html          documentation and demo page
assets/js/push.js   the plugin
assets/css/push.css sidebar, toggle and sidebar-nav styles
assets/…            Bootstrap 3, jQuery, Glyphicons and docs styles used by the demo
docs/screenshots/   README images
```

## Known limits

- Built for Bootstrap 3 only (relies on its `transition.js` and helper classes); not tested with Bootstrap 4/5.
- The docs page's "Via JavaScript" and "Methods" sections still contain placeholder text.
- The demo markup uses the class `glyphicon-hamburger-menu`, which Bootstrap 3.3.7 does not define (its class is `glyphicon-menu-hamburger`, used in the examples above).
- Finding fixed elements scans every element on the page (`$('*')`) on each open/close.

## License

There is no LICENSE file. The header of `push.js` says Apache License 2.0, while the footer of `index.html` says the code is MIT and the documentation CC BY 3.0.
