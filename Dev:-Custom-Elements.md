Audience
----- |
Contributors

Please review ["Building Components"](https://developers.google.com/web/fundamentals/web-components/) from Google.

# Appearance and Styling

## Focus on layout
Branding/theming of custom elements should be contained in `helix-ui.css`

## Avoid styling Light DOM elements from Shadow DOM
The `::slotted()` selector is available, but it has limitations on what can be styled 
and it has lower specificity/priority than Light DOM CSS.


# Theming API
Theming should be handled in `helix-ui.css` via custom properties (a.k.a. CSS variables).
This keeps branding of Helix in an easily replaceable stylesheet rather than hard coded.

## Default Styling
Custom elements should have grayscale defaults in the `:host {}` block of the Shadow DOM CSS.

  * `:host {}` definitions are easily overridable by Light DOM styles


# Communicating with Custom Elements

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

# Custom Form Controls



## Persistent States
Persistent states exist without User interaction.

* Default
* Invalid / Valid
* Disabled / Enabled
* Checked / Unchecked
* Selected / Unselected

## Interactive States
* Hovered
* Focused
* Pressed

## Transient States
* Loading
* Pending
* Indeterminate