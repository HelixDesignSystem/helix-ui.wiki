Audience
----- |
Contributors

Please review ["Building Components"](https://developers.google.com/web/fundamentals/web-components/) from Google.

## Autonomous Custom Elements
This is likely what folks are referring to when they say "custom elements".  
Autonomous custom elements implement behavior from "scratch" (they actually 
inherit base functionality from `HTMLElement`).  This type of custom element is 
very similar to components in React or VueJS and element directives in Angular 1

_Example_
```html
<my-stuff></my-stuff>
<x-foobar></x-foobar>
```

## Customized Built-in Elements

These elements extend functionality of native elements, like `<button>`. 

**NOTE: There is currently no support for these types of custom elements in ANY browser.**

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
      the ShadowDOM, so it's easier to theme.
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
* To style, _just_ the body, you would need to hope that the ShadowDOM 
  implementation has provided you a way to do so. 
  * If the implementation _doesn't allow it_, you'll have to wait for an update.
  * If you are able to successfully style the content, the style is brittle 
    because it is dependent on that specific implementation of `hx-thing`.  It's
    likely that an update to the ShadowDOM _could_ break consuming apps.
* This implementation is less intuitive, because it requires memorization of 
  special html attributes (`slot="..."`) and values. 
  * These values are dependent on the ShadowDOM implementation, so it's likely 
    that an update to the ShadowDOM _could_ break consuming apps.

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


# Theming
Theming should be handled in `helix-ui.css`, either via custom properties 
or direct element styling. This keeps branding of Helix in an easily replaceable 
stylesheet.

## Custom Properties
Elements whose appearance is being handled purely within the ShadowDOM should
try to implement those styles using CSS Variables (i.e., "Custom Properties").
While not all browsers support custom properties, there are ways to implement
fallback styles.

**NOTE:** Fallback styles should be grayscale to ensure a sane baseline for 
older browsers.

## Native Form Controls
There will be cases where developers cannot use custom form control elements and 
have to rely on native HTML functionality.  In this scenario, we should prsovide
CSS to apply styles to native form elements so that they are as close as 
possible to Helix specifications.

**NOTE:** It is unrealistic to expect fully compliant styling.


# Communicating with Custom Elements

[[https://github.com/rackerlabs/helix-ui/blob/wiki-assets/custom%20element%20interface.png|alt=Custom Element Interface (elements & properties IN, events OUT)]]


Use Properties and Attributes to get/set configurations of a custom element.

* **Do not use Attributes for complex primitives** (Object, Array, etc.)
* Attributes always consumed as Strings in the element definition.
  * You may have to coerce certain values to other native primitives.

### Use properties to modify state
Using functions to modify state adds unnecessary complexity to both 
implementation and consumption.

**Do**
```javascript
elReveal.open = true;
elReveal.open = false;
elReveal.open = !elReveal.open;
```

**Don't**
```javascript
elReveal.open();
elReveal.close();
elReveal.toggle();
```

### Use custom events to announce state change.
Emit custom events in `attributeChangedCallback()` to ensure maximum 
compatibility with client-side frameworks. This provides "callback-like" logic 
for event listeners in consuming applications.



# Custom Form Controls
Custom form controls are elements that provide consistent behavior and 
appearance, across supported browsers, for the purposes of submitting form data
(e.g. Date Picker, Time Picker, Checkbox, Radio, etc.). Custom form controls are
not natively supported by browsers and will rely upon some guidelines to ensure
maximum compatibility with consuming applications.

## Do not attempt to support native form functionality
**TL;DR** - It's too complex to tackle, given current browser limitations.

Native `<form>` elements do not know how to submit data gathered in custom
control elements. This is a limitation with how the `<form>` element is 
hardwired to work only with native form elements.  Currently, no API exists to 
tap into the hardwired behavior, so the only way to add compatibility is to 
dynamically inject one of the supported elements into the LightDOM (surrogate 
control). This should allow the native `<form>` element to submit the captured 
value of the custom control along with the rest of the form data.

While this may be sound in theory, there are many variables that add complexity 
to the equation...

* How do client-side libraries handle the surrogate control as its custom 
  control is added/removed from the DOM?
* How do we keep the value of the surrogate control synchronized with the 
  internal state of the custom control in an efficient manner?
* How do we ensure that only one surrogate control is created?
* How do we remove the surrogate control if it's no longer needed?
* How do event listeners affect functionality?
* etc.

## Events and ShadowDOM
As mentioned above in "Communicating with Custom Elements", use events to 
announce state change within custom elements. This provides a consistent API for 
client-side libraries to use in synchronizing overall application state. By 
using native form elements (e.g. `<input>`, `<textarea>`, `<select>`, etc.) in 
the ShadowDOM, we can piggyback off of existing browser functionality.

* Events that originate from the native elements will bubble up and retarget
  the custom control elements (no need to emit custom events).
* Built-in browser heuristics, accessibility, and functionality can be leveraged
  to help provide needed functionality

_Example: `<hx-checkbox>`_
```html
<!-- Shadow DOM -->
<div id="wrapper">
  <input type="checkbox" />
  <div id="control">
    <hx-icon type="checkmark"></hx-icon>
    <hx-icon type="minus"></hx-icon>
  </div>
</div>
```
With the above markup, we can consistently style the appearance of the 
`div#control` element based on the state of the native checkbox input using 
sibling selectors (`input:checked + #control`). Combined with some default 
styling, the user will only see the styled control, but they'll be interacting 
with the native checkbox (win-win for accessibility, appearance, and behavior).


## Persistent States
Persistent states exist without User interaction. These states typically are 
configured through HTML attributes. Sometimes it makes sense to apply an 
associated JavaScript property to the element, as well.

State | Attribute | Property
----- | ----- | -----
**Default** | n/a | n/a
**Disabled** | `<hx-foo disabled>` | `elFoo.disabled = {Boolean}`
**Indeterminate** | `<hx-foo indeterminate>` | `elFoo.indeterminate = {Boolean}`
**Invalid** | `<hx-foo invalid>` | `elFoo.invalid = {Boolean}`
**Selected** | `<hx-foo checked>` | `elFoo.checked = {Boolean}`

## Interactive States

**NOTE:** Interactive states may be applied in addition to Persistent states.

Interactive states require User interaction. These states occur with user 
interaction and are styled using pseudo classes. 

State | Selector | Events
----- | ----- | -----
**Blurred** | n/a | `blur`
**Focused** | `:focus` | `focus`
**Hovered** | `:hover` | `mouseover`, etc.
**Pressed** | `:active` | `mousedown`, `keydown`, `touchstart`, etc.
