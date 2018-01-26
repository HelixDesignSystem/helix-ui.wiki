Audience
----- |
Contributors

Please review ["Building Components"](https://developers.google.com/web/fundamentals/web-components/) from Google.

## Autonomous Custom Elements
This is likely what folks are referring to when they say "custom elements".  Autonomous custom elements implement behavior from "scratch" (they actually inherit all functionality of `HTMLElement`).  This type of custom element is very similar to components in React or VueJS and element directives in Angular 1.

_Example_
```html
<my-stuff></my-stuff>
<x-foobar></x-foobar>
```

## Customized Built-in Elements

These elements extend functionality of native elements, like `<button>`. 

**NOTE: There is currently no native support for these types of custom elements in any browser.**

_Example_
```html
<button is="fancy-button">Fancy Button</button>
```

# Appearance and Styling

* Branding/theming of custom elements should be contained in `helix-ui.css`.
* Custom elements _**should not alter document flow**_ as they upgrade.

## Implement as much as possible in Light DOM
To get around flash of unstyled content before custom elements upgrade, it's 
necessary to have Light DOM styling to set default display and arrangement of 
custom elements. As such, it makes sense to keep all `:host` styles in the Light 
DOM to keep CSS as organized as possible (and to reduce JavaScript file size).

### Placeholder Custom Elements
Because we don't know which elements will need accessibility support added to 
them, it's beneficial to create placeholder custom elements for the purposes of 
consumption. This has a few advantages:

1. **It's more flexible.**
    * We can always add JavaScript to upgrade behavior of these elements without 
      the need for consumers to change their source code (e.g., automatically 
      adding aria attributes in the future)
2. **It's easier to style.**
    * Given the Light DOM CSS strategy above, we don't need to embed styles in 
      the shadow DOM, so it's easier to theme.
3. **It provides a simpler implementation.**
    * Rather than using named slots on random Light DOM elements, we can achieve 
      similar results with more control over the declarative API.

#### _Avoid_
```html
<hx-thing>
  <header slot="head">I'm the head</header>
  Blah blah blah
  <footer slot="foot">I'm the foot</footer>
</hx-thing>
```
* If we need to add `role` or aria attributes to the implementation above, it 
  would require consumers to modify their application source to be compliant.
  * This results in a breaking change to the implementation which slows down 
    innovation when you consider our documented release cadence 
    (one major release per year).
* To style, _just_ the body, you would need to hope that the Shadow DOM 
  implementation has provided you a way to do so. 
  * If the implementation _doesn't allow it_, you'll have to wait for an update.
  * If you are able to successfully style the content, the style is brittle 
    because it is dependent on that specific implementation of `hx-thing`.  It's
    likely that an update to the Shadow DOM _could_ break consuming apps.
* This implementation is less intuitive, because it requires memorization of 
  special html attributes (`slot="..."`) and values. 
  * These values are dependent on the Shadow DOM implementation, so it's likely 
    that an update to the Shadow DOM _could_ break consuming apps.

#### _Recommended_
```html
<hx-thing>
  <hx-thinghead>I'm the head</hx-thinghead>
  <hx-thingbody>Blah blah blah</hx-thingbody>
  <hx-thingfoot>I'm the foot</hx-thingfoot>
</hx-thing>
```
* Automatically adding `role` or aria attributes to any of the elements above is 
  an _enhancement_ that won't break existing APIs.
  * Consuming developers likely would not need to change their markup to be 
    compliant with required functionality.
* This implementation is similar to how `thead`, `tbody`, and `tfoot` elements 
  behave in relation to HTML tables.

## Avoid styling Light DOM elements from Shadow DOM
The `::slotted()` selector is available, but it has limitations on what can be 
styled and it has lower specificity/priority than Light DOM CSS.


# Theming API
If Shadow DOM is unavoidable, theming should be handled in `helix-ui.css` via 
custom properties (a.k.a. CSS variables). This keeps branding of Helix in an 
easily replaceable stylesheet rather than hard coded.

## Default Styling
Custom elements should have grayscale defaults in the `:host {}` block of the 
Shadow DOM CSS.

  * `:host {}` definitions are easily overridable by Light DOM styles


# Communicating with Custom Elements

[[https://github.com/rackerlabs/helix-ui/blob/wiki-assets/custom%20element%20interface.png|alt=Custom Element Interface (elements & properties IN, events OUT)]]


Use Properties and Attributes to get/set configurations of a custom element.

* **Do not use Attributes for complex primitives** (Object, Array, etc.)
* Attributes always consumed as Strings in the element definition.
  * You may have to coerce certain values to other native primitives.

### Use properties to modify state
Using functions to modify state adds unnecessary complexity to both 
implementation and consumption.

YES | NO
----- | ----- 
`elReveal.open = true` | `elReveal.open()`
`elReveal.open = false` | `elReveal.close()`
`elReveal.open = !elReveal.open` | `elReveal.toggle()`

### Use custom events to announce state change.
This provides "callback-like" logic for event listeners in consuming apps.

* Emit events in `attributeChangedCallback()` to ensure maximum compatibility 
  with client-side frameworks.


# Custom Form Controls

## Persistent States
Persistent states exist without User interaction. These states typically are 
configured through HTML attributes. Sometimes it makes sense to apply an 
associated JavaScript property to the element, as well.

* **Default**
* **Invalid** / **Valid**
  * Add/remove the `invalid` HTML attribute
  * Update the `.invalid` property
* **Disabled** / **Enabled**
  * Add/remove the `disabled` HTML attribute.
  * Update the `.disabled` property
* **Selected** / **Deselected**
  * Add/remove the `checked` HTML attribute.
* **Indeterminate** / **Determinate**
  * Add/remove the `indeterminate` HTML attribute.
  * Update the `.indeterminate` property.
* 

## Interactive States
Interactive states require User interaction. These states occur with user 
interaction and are styled using pseudo classes

* **Hovered**
  * Use the `:hover` CSS selector
* **Focused**
  * Use the `:focus` CSS selector
* **Pressed**
  * Use the `:active` CSS selector
  * a.k.a. "clicked", "tapped", "active"

## Transient States
Transient states are those that take place between persistent and/or interactive 
states. These states are typically applied/removed via JavaScript logic and 
should likely have a matching property on the element.

* **Loading**
  * Apply the `loading` HTML attribute
  * Update the `.loading` property