Even though HelixUI strives to remain platform-agnostic, we also want to build functionality in a way that provides the least resistance for integration into a consumer's technology stack. As such, you should avoid implementing any business logic into new functionality (no API calls, no permission/authorization logic, no URLs, etc.).

Click one of the links below to read about HelixUI compatibility for various frameworks.

| Framework | Versions | Supported? |
| ----- | ----- | ----- |
| [Vanilla HTML / No Framework](#vanilla-html) | n/a | **YES** |
| [AngularJS](#angularjs-1x) | `0.x - 1.x` | _no_ |
| [Angular](#angular-2) | `2.0+` | **YES** |
| [React 15](#react-15) | `15.x` | _no_ |
| [React 16+](#react-16) | `16.0+` | **YES** |
| [VueJS 2.x](#vuejs-2x) | `2.x` | **YES** |

Keep reading to learn more about framework compatibility issues and strategies to correct or work around them.

# Vanilla HTML
_(a.k.a. No framework)_

* Be aware of built-in methods and properties of HTMLElement and its prototype chain.
  * [Node](https://developer.mozilla.org/en-US/docs/Web/API/Node) &larr;
    [Element](https://developer.mozilla.org/en-US/docs/Web/API/Element) &larr;
    [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)
* **WARNING**: Be aware that `autocomplete` for forms has browser compatibility issues.
  * [caniuse (autocomplete)](https://caniuse.com/#search=autocomplete)
  * [chromium bug (ignores autocomplete)](https://bugs.chromium.org/p/chromium/issues/detail?id=468153#c164) - _wontfix_
  * [chromium bug (valid use cases for autocomplete)](https://bugs.chromium.org/p/chromium/issues/detail?id=587466)
  * [whatwg (autofill)](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofill)

# AngularJS 1.x
**AngularJS (0.x - 1.x) is not supported.**

However, according to [custom-elements-everywhere.com](https://custom-elements-everywhere.com/#angularjs), AngularJS 1.7.8 has perfect compatibility with custom elements.  Compatibility with earlier versions of AngularJS 1.x are unknown, though.

If you are using AngularJS, you might want to consider upgrading or porting to a modern framework.  As [announced by the AngularJS team](https://blog.angular.io/stable-angularjs-and-long-term-support-7e077635ee9c), AngularJS 1.7 is the last feature release and will remain in a 3-year Long Term Support period.  On June 30, 2021, AngularJS will reach the end of its support.


# Angular 2+

## @angular/cli
If you want use [`@angular/cli`](https://www.npmjs.com/package/@angular/cli) to bootstrap your application, you'll need to make sure to do the following to ensure maximum compatibility with HelixUI.

1. copy `node_modules/helix-ui/` assets to `src/assets/helix-ui/`
2. copy `node_modules/@webcomponents/webcomponentsjs/` assets to `src/assets/webcomponentsjs/`
3. update `src/index.html` contents with official [Helix layout markup](https://rackerlabs.github.io/helix-ui/components/layouts/)
4. make sure `<link>` and `<scripts>` in `src/index.html` point to files in `src/assets/helix-ui` and `src/assets/webcomponentsjs`
5. add `CUSTOM_ELEMENTS_SCHEMA` to the list of schemas in `src/app/app.module.ts` (see snippet below)
  *  Configures angular that to allow 3rd-party custom elements.

```typescript
/* 
 * src/app/app.module.ts 
 */
import { BrowserModule } from '@angular/platform-browser';
import { NgModule, CUSTOM_ELEMENTS_SCHEMA } from '@angular/core';

import { AppComponent } from './app.component';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule
  ],
  providers: [],
  bootstrap: [AppComponent],
  schemas: [ CUSTOM_ELEMENTS_SCHEMA ]
})
export class AppModule { }
```

# React 15
**React 15 is not supported.** 

It lacks support for the `slot` attribute, which is required in order to take advantage of Light DOM redistribution into Shadow DOM slots.  For this redistribution to happen, the `slot` attribute needs to be present in the rendered markup.

React 15 ignores unknown attributes and `slot` isn't a known attribute, so it's missing from the rendered markup. This results in Light DOM elements being redistributed into the wrong Shadow DOM slots.

_Assume the following React/JSX Template:_
```html
<hx-custom-element>
  <p id="first">
    I will be redistributed into the default, unnamed slot in Shadow DOM.
  </p>

  <p id="second" slot="extra">
    I should be redistributed into the "extra" slot in Shadow DOM.
    React 15 doesn't include [slot="extra"], so I get redistributed 
    into the default, unnamed slot instead.
  </p>
</hx-custom-element>
```

_React 15 Renders the following:_ (notice how `slot` is missing from `<p id="second">`)
```html
<hx-custom-element>
  <p id="first">...</p>
  <p id="second">...</p>
</hx-custom-element>
```

_React 16+ Renders the following:_ (the `slot` attribute is still present)
```html
<hx-custom-element>
  <p id="first">...</p>
  <p id="second" slot="extra">...</p>
</hx-custom-element>
```

# React 16+
* _TODO:_ Using `ref` to attach event listeners
* **Warning**: React's synthetic events violate non-bubbling specifications.
  * It is a "known and intentional deviation".
  * See [facebook/react#12786](https://github.com/facebook/react/issues/12786) and [facebook/react#6410](https://github.com/facebook/react/issues/6410) for information.

## React Component Lifecycle
All `HTMLElement` (custom element) lifecycle methods are executed in `render()`

### Mount Phase
1. `React.Component` - **constructor**
2. `React.Component` - **componentWillMount()**
3. `React.Component` - **render()**
    1. `HTMLElement` - create/connect
        1. **constructor**
        2. **attributeChangedCallback()**
        3. **connectedCallback()**
4. `React.Component` - **componentDidMount()**

### Unmount Phase
1. `React.Component` - **componentWillUnmount()**
2. `React.Component` - **render()**
    1. `HTMLElement` - _disconnect_
        1. **disconnectedCallback()**

### Update Phase
1. `React.Component` - **componentWillUpdate()**
2. `React.Component` - **render()**
    1. `HTMLElement` - _disconnect_
        1. **disconnectedCallback()**
    1. `HTMLElement` - _create/connect_
        1. **constructor**
        2. **attributeChangedCallback()**
        3. **connectedCallback()**


# Vue 2.x
* Ignore HelixUI custom elements via:
  * `Vue.config.ignoredElements = [ /^hx-/ ];`
* **FYI**: nesting a `<div>` within a `<p>` seems to break data binding in VueJS 2.5 
  * ([codepen example](https://codepen.io/CITguy/pen/gKWVBE))
  * trying to track down the reason why this breaks
  * To be continued...

# Resources
* [Custom Elements Everywhere](https://custom-elements-everywhere.com/)
* [Bypass synthetic event system for Web Component events (React)](https://github.com/facebook/react/issues/7901)  (facebook/react#7901)
* [Stable AngularJS and Long Term Support](https://blog.angular.io/stable-angularjs-and-long-term-support-7e077635ee9c)
* [ECMAScript Feature Compatibility Table](https://kangax.github.io/compat-table/)