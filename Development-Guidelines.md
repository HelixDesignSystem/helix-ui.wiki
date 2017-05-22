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
