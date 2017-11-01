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

## Custom Elements
Please review ["Building Components"](https://developers.google.com/web/fundamentals/web-components/) from Google.

### Focus on Layout and Behavior
* Appearance of custom elements should be handled in HelixUI CSS stylesheet.

### Theming Custom Elements
* Theming should be handled in separate stylesheet via Custom Properties (a.k.a. CSS Variables)
  * Easily overridable styles should be put in `:host {}` block in Shadow DOM.
  * For theming support of Shadow DOM elements, provide grayscale defaults and allow overrides via Custom Properties.

### Avoid styling Light DOM elements from Shadow DOM
The `::slotted()` selector is available, but it has limitations on what can be styled 
and it has lower specificity/priority than Light DOM CSS.

### Communicating with Custom Elements

[[https://github.com/rackerlabs/helix-ui/blob/wiki-assets/custom%20element%20interface.png|alt=Custom Element Interface (elements & properties IN, events OUT)]]


Use Properties and Attributes to get/set configurations of a custom element.

* **Do not use Attributes for complex primitives** (Object, Array, etc.)
* Attributes always consumed as Strings in the element definition.
  * You may have to coerce certain values to other native primitives.

### Use properties to modify state
Using functions to modify state adds unnecessary complexity to both implementation and consumption.

YES | NO
----- | ----- 
`elReveal.open = true` | `elReveal.open()`
`elReveal.open = false` | `elReveal.close()`
`elReveal.open = !elReveal.open` | `elReveal.toggle()`

### Use custom cvents to announce state change.
This provide "callback-like" logic to attach listeners in consuming application source code.