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
Please review the [Custom Element Best Practices](https://developers.google.com/web/fundamentals/web-components/best-practices) guide from Google.

* Focus on layout and behavior
  * Behavior and element layout must remain consistent.
* Theming to be handled in separate stylesheet via Custom Properties (a.k.a. CSS Variables)
  * Grayscale defaults, overridable via Custom Properties
* Avoid modifying state in the parent document.
  * Avoid styling Light DOM elements from Shadow DOM.
* **Element input**: properties and attributes
  * Provides a "configuration" and interaction API of sorts for the element.
  * Avoid using methods to modify element state. Use properties instead.
    * e.g. `MyDatePicker.open = true;` vs. `MyDatePicker.open();`
* **Element output**: DOM Events
  * Provides "callback-like" logic to attach custom event listeners in consuming application source code.

## JavaScript Development
* ES6 Compatibility
  * http://kangax.github.io/compat-table/es6/

## CSS Development
* [Mobile First Media Queries](https://css-tricks.com/logic-in-media-queries/#article-header-id-6)

### Targeting Distributed Elements
The `<slot>` element itself cannot be styled. It is a placeholder to redistribute nodes from the LightDOM and has no DOM presence to style. However, if you give a `<slot>` an ID (`<slot id="stuff">`), you can target redistributed elements via the `::slotted()` pseudo-element in the ShadowDOM CSS.

### Spacing
* Use `rem` as the unit. This will ensure that spacing remains equivalent if the base font size changes (change in zoom level).