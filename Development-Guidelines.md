## Follow Semantic Versioning
`<Major>.<Minor>.<Patch>[-<Revision>]` (as `YYYY.MM.DD-N`)
* **Major**: Breaking Change
  * A developer **_will need to modify_** their application code to consume new APIs.
* **Minor**: New Feature
  * Library assets should be backward-compatible with existing application code.
  * A developer _may need to modify_ their application code to address bug fixes shipped alongside new features.
* **Patch**: Bug Fixes
  * A developer _may need to modify_ their application code to address a correction in the library APIs.
* **Revision**: same-day bug fix _(optional)_
  * A developer _may need to modify_ their application code to address a correction in the library APIs.

## Keep it Generic
HelixUI should be built in a way that any element provided can be use in any web application.

* Avoid implementing Rackspace-specific business logic
  * No API calls
  * No Permission/Authorization logic
  * No URLs
  * etc.

## Element Design / Behavior
* Focus on layout and behavior
  * Behavior and element layout must remain consistent.
* Theming to be handled in separate stylesheet via Custom Properties (a.k.a. CSS Variables)
  * Grayscale defaults, overridable via Custom Properties
* Avoid modifying state in the parent document.
* **Element input**: properties and attributes
  * Provides a "configuration" and interaction API of sorts for the element.
  * Avoid using methods to modify element state. Use properties instead.
    * e.g. `MyDatePicker.open = true;` vs. `MyDatePicker.open();`
* **Element output**: DOM Events
  * Provides "callback-like" logic to attach custom event listeners in consuming application source code.

## JavaScript Development
* ES5 Compatibility
  * Because IE
  * Use [native-shim.js](https://github.com/webcomponents/custom-elements/blob/master/src/native-shim.js) to shim v1 support for legacy browsers (i.e. Internet Explorer).
    * **DO NOT COMPILE THIS FILE!** (see snippet below for proper implementation)
    * This file is expected to throw a syntax error in IE11, because there's no way to properly detect ES6 support.
  * Use [webcomponents-lite.js](https://github.com/webcomponents/webcomponentsjs/blob/master/webcomponents-lite.js) to apply v1 Web Components API polyfills
    * Do not compile. This file is good to go as-is.
* ES6 Compatibility
  * http://kangax.github.io/compat-table/es6/

```html
<body>
  ...
  
  <!-- 
    Because we have to ship ES5 code, but Custom Elements needs ES6 classes,
    the native shim will polyfill for older browsers, but will also correctly 
    apply for modern browsers running ES5-compiled code.
  -->
  <div id="native-shim">
    <script>
      /* Do not apply Native Shim for browsers that do not support windo.customElements */
      if (!window.customElements) {
        var shimContainer = document.getElementById('native-shim');
        shimContainer.parentElement.removeChild(shimContainer);
      }
    </script>
    <script src="path/to/native-shim.js"></script>
  </div>

  <!-- Now load v1 polyfills -->
  <script src="path/to/webcomponents-lite.js"></script>
</body>
```

### Applying a Shadow Root
```javascript
this.attachShadow({ mode: 'open' });
this.shadowRoot.innerHTML = '<b>Hi!</b>';
```


## CSS Development
* [Mobile First Media Queries](https://css-tricks.com/logic-in-media-queries/#article-header-id-6)

### Targeting Distributed Elements
The `<slot>` element itself cannot be styled. It is a placeholder to redistribute nodes from the LightDOM and has no DOM presence to style. However, if you give a `<slot>` an ID (`<slot id="stuff">`), you can target redistributed elements via the `::slotted()` pseudo-element in the ShadowDOM CSS.

### Spacing
* Use `margin` for space **between** elements.
* Use `padding` for space **within** elements.
* Use `rem` as the unit. This will ensure that spacing remains equivalent if the base font size changes (change in zoom level).

### Use default browser `:focus` styles
As the number of potential focusable elements increases, this becomes more and more difficult to maintain.
