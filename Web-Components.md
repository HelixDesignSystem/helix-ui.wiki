# Web Components
Below are research notes around the consumption of the Web Component technologies.

## HTML Templates

API    | Chrome | Opera | Safari | Firefox | Edge
----- | -------- | ------ | ------ | ------- | -----
HTML Templates | [26+](https://www.chromestatus.com/feature/5207287069147136) | [15+](https://www.chromestatus.com/feature/5207287069147136) | 7.1+ (Mavericks) | [22+](https://platform-status.mozilla.org/#html-templates) | [Build 10547+](https://developer.microsoft.com/en-us/microsoft-edge/platform/status/templateelement/)

## Custom Elements (v1)
API | Chrome | Opera | Safari | Firefox | Edge
----- | ----- | ----- | ----- | ----- | -----
Custom Elements | [54+](https://www.chromestatus.com/feature/4696261944934400) | [41+](https://www.chromestatus.com/feature/4696261944934400) | [10.1+](https://developer.apple.com/library/content/releasenotes/General/WhatsNewInSafari/Articles/Safari_10_1.html) | Polyfill | Polyfill

APIs Handle:
* Registration
* Element Lifecycle Methods

### Autonomous Custom Element
This is what people are talking about most of the time when they refer to a "Custom Element". It is a completely new element that does not extend any existing behavior in the browser.

```javascript
class FancyTabs extends HTMLElement { 
  /* ... */
}
class FancyTab extends HTMLElement {
  /* ... */
}
```

```html
<fancy-tabs>
  <fancy-tab><!-- ... --></fancy-tab>
  <!-- ... -->
</fancy-tabs>
```

### Custom Built-In Element
A custom built-in element is one that extends the native functionality of existing browser functionality. It allows the developer to apply additional functionality to existing elements.

```javascript
class FancyButton extends HTMLButton {
  /* ... */
}
```

```html
<button is="fancy-button">Fancy!</button>
```

* (2017-04-03) Currently not supported by any browser.
  * See [the W3C discussion](https://github.com/w3c/webcomponents/issues/509)
  * See [chromestatus.com](https://www.chromestatus.com/feature/4670146924773376)
* Extend native elements using the `is` property.
  * Does not extend `HTMLElement`, but one of its children (e.g. `HTMLButtonElement`, `HTMLInputElement`, etc.)
* Possible Solution
  * Wrapping native elements
    * See [Writing a web component that wraps a standard HTML element might alleviate the need for is="" syntax](https://component.kitchen/blog/posts/writing-a-web-component-that-wraps-a-standard-html-element-might-alleviate-the-need-for-is-syntax)
  * [basic-web-components](https://github.com/basic-web-components/basic-web-components)
    * Uses a workaround to extend native elements.
    * Essentially a proxy to native element classes.
  * For form controls, injecting a hidden input into LightDOM to keep in sync with custom control state.




## Shadow DOM

API    | Chrome | Opera | Safari | Firefox | Edge
----- | -------- | ------ | ------ | ------- | -----
ShadowDOM | [53+](https://www.chromestatus.com/feature/4667415417847808) | [40+](https://dev.opera.com/blog/opera-40/) | [10+](https://developer.apple.com/library/content/releasenotes/General/WhatsNewInSafari/Articles/Safari_10_0.html) (El Capitan) | In Development\* | N/A\*

<small>\* See ["Polyfills"](#polyfills)</small>

* Isolates custom element markup and styles.
* Provides template insertion points via the `<slot>` element.
* https://hayato.io/2016/shadowdomv1/

### Styling
* External CSS Stylesheets can be used.
  * However, does not work with supplemental CSS files (i.e. Font Awesome won't load its web fonts)
* Web component styles should be encapsulated, so that it does not depend on any external resources to function
* outside-in (LightDOM to ShadowDOM)
  * Use documented CSS Variables to apply customization.
* inside-out (ShadowDOM to LightDOM)
  * Only use `:host` selectors.
* Does not provide new breakpoint context. 
  * `@media` query breakpoints still constrained to document width.

#### AVOID
Avoid using the following:

* `::shadow` and `/deep/` - these selectors are deprecated. 
  * Use CSS Variables for styling custom elements.
* `::slotted` - this selector produces side-effects in the consuming document.
  * Helix elements should remain inert with respect to styling LightDOM elements.
* `@apply` - besides Chrome, browser support for `@apply` rules is basically non-existent.
* `@import` - doesn't allow for us to implement self-contained styles within elements
* `<link rel="stylesheet”>` - some browsers ignore the use of `<link rel="stylesheet">` tags in the shadow DOM 

#### CSS Properties Override CSS Variables
This is one of those behaviors that make sense once you see it, but might trip up new devs.

```css
/* (template for <my-element>) */
:host {
  color: var(--my-element-color, black);
}
```

```html
<!-- Using and styling <my-element> in a document. -->
<style>
  my-element.foo {
    --my-element-color: blue;
  }
  my-element.bar {
    color: red;
    --my-element-color: purple;
  }
</style>
<my-element>I am black!</my-element>
<my-element class="foo">I am blue!</my-element>
<my-element class="bar">I am red!</my-element>
```

The `my-element.bar` tag will have red text, because CSS Variables only override _values_ while the `color` property overwrites the _entire property_ definition.



### Custom Properties
API    | Chrome | Opera | Safari | Firefox | Edge
----- | -------- | ------ | ------ | ------- | -----
CSS3 Variables | 49+ | 36+ | 9.1+ | 31+ | 15+

Custom properties (a.k.a. *"CSS Variables"*) are your interfaces to theming the ShadowDOM.

```html
<template id="my-element.html">
    <style>
        /* Refers to the literal <my-element> tag. */
        :host { 
            display: block; 
        }
        #wrapper {
            /* if --my-text-color isn't defined, default to #333 */
            color: var(--my-text-color, #333);
        }
    </style>
    <div id="wrapper">
        <slot></slot>
    </div>
</template>
```


## HTML Imports

API    | Chrome | Opera | Safari | Firefox | Edge
----- | -------- | ------ | ------ | ------- | -----
HTML Imports | [36+](https://www.chromestatus.com/feature/5144752345317376) | [23+](https://www.chromestatus.com/feature/5144752345317376) | N/A\* | N/A\* | N/A\*

<small>\* See ["Polyfills"](#polyfills)</small>

* Import an HTML document similar to how other programming languages do.

```html
<head>
    <link rel="import" href="path/to/some/file.html" />
</head>
```

## Data Binding
Two things required to accomplish this task:

### 1. Variable/State Observation
ES6 has a Proxy object that would allow us to wire up an observable-like scope context. However, Proxy cannot be polyfilled for older browsers (namely IE), because its functionality has to be built into the javascript engine. Unfortunately, there's no standalone library to consume within a library we write from scratch. Polymer and Skate.js both implement a props or properties interface to do something similar. However, it is not worth the time to reverse engineer.

### 2. Template Rendering
Polymer and Skate.js implement a render() (or similar) function to update the view based on changes of an element's state. As I continue prototyping, I'm finding it more and more difficult to implement complicated views without some sort of templating library. Without even looking at internal functionality of those libraries, I discovered that I was reimplementing functionality that already exists in 3rd party libraries.

## Polymer vs Skate.js
Polymer and Skate are like Angular and React. The way you define elements in each is very similar to the library it was originally developed to work with. Polymer was designed to be used with Angular 2, while Skate.js was originally developed to be used with React. Skate.js uses JSX to render its views (same as React), while Polymer has an angular-like syntax for data binding in its views.

While both libraries result in native web components, it's more challenging to adapt Skate.js for use with anything other than React/hyperscript. Additionally, several web components in the wild already make use of Polymer, so HelixUI elements would be more likely to integrate with 3rd party web components if took advantage of Polymer.


## Polyfills
* [webcomponents/webcomponentsjs](https://github.com/webcomponents/webcomponentsjs): v1 APIs
  * ShadowDOM
  * HTML Import
  * HTML Templates
  * Custom Elements
    * [Simple Element Test](https://github.com/webcomponents/webcomponentsjs/blob/master/tests/imports/simple-element.html)
* [ShadyCSS](https://github.com/webcomponents/shadycss)
  * No IE support: https://github.com/webcomponents/shadycss/issues/29
  * Provides:
    * CSS Custom Properties
    * CSS Mixins with `@apply` support (https://blog.hospodarets.com/css_apply_rule)
    * ShadowDOM V1 style encapsulation
  * included in `webcomponents/webcomponentsjs`

## Resources
* [webcomponents.org](https://www.webcomponents.org/)
* [Custom Elements v1: Reusable Web Components](https://developers.google.com/web/fundamentals/getting-started/primers/customelements)
* [SkateJS](https://skatejs.gitbooks.io/skatejs/content/): Library to help with defining custom elements.
* [ShadowDOM CSS Cheat Sheet](http://robdodson.me/shadow-dom-css-cheat-sheet/)
* [Some stuff that doesn't work between the DOM and Shadow DOM](https://www.paciellogroup.com/blog/2014/03/stuff-doesnt-work-dom-shadow-dom/)
  * Need to verify if points are still valid (written in 2014).
* Prototypes
  * [Theming](http://output.jsbin.com/hihemo)


### Libraries
* [Polymer 1.0](https://www.polymer-project.org/)
  * [Polymer: Browser Compatibility](https://www.polymer-project.org/1.0/docs/browsers)
* [Polymer 2.0](https://www.polymer-project.org/2.0/docs/devguide/feature-overview)
  * Greatly simplified their API to be more native.
* [Skate.js](https://skatejs.gitbooks.io/skatejs/content/)