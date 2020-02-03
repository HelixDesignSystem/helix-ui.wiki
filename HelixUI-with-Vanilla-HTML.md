_(a.k.a. No framework)_



## Installing
### Prerequisites

1. Latest stable NodeJS (for the `npm` and `npx` command-line utilities)
2. `helix-ui` v0.18.0 or later

### Assumptions

_(all paths are relative to the root of the project directory)_

1. Web server assets live in `public/`
2. Application assets live in `public/assets/` (coded by you)
3. Vendor assets live in `public/vendor/` (coded by 3rd party)

### Instructions

#### 1. Install NPM Assets

```shell
npm install helix-ui vendor-copy
```

* [`vendor-copy`](https://www.npmjs.com/package/vendor-copy) allows you to automatically copy bundled assets to your project after `npm install`.

#### 2. Configure package.json

##### 2.1 - Modify package.json
Include the following configurations:

```javascript
{
  "scripts": {
    "postinstall": "vendor-copy"
  },
  "vendorCopy": [
    {
      "from": "node_modules/helix-ui/node_modules/@webcomponents/webcomponentsjs/webcomponents-loader.js",
      "to": "public/vendor/webcomponents-loader.js"
    },
    {
      "from": "node_modules/helix-ui/node_modules/@webcomponents/webcomponentsjs/bundles",
      "to": "public/vendor/bundles"
    },
    {
      "from": "node_modules/helix-ui/dist/css/helix-ui.min.css",
      "to": "public/vendor/helix-ui.min.css"
    },
    {
      "from": "node_modules/helix-ui/dist/js/helix-ui.module.min.js",
      "to": "public/vendor/helix-ui.module.min.js"
    },
    {
      "from": "node_modules/helix-ui/dist/js/helix-ui.min.js",
      "to": "public/vendor/helix-ui.min.js"
    }
  ]
}
```

##### 2.2 - Copy Vendor Assets
Run the following to copy files configured via the `vendorCopy` configuration, above.

```shell
npx vendor-copy
```

_NOTE: You may also want to verify that your `postinstall` script is working as expected, by running `npm install`._

#### 3. Consuming Assets in your App

Follow the instructions in the "Getting Started" guide, starting from ["Consuming Assets"](https://helixdesignsystem.github.io/helix-ui/guides/getting-started/#consuming-assets) 
_(we've already handled steps 1 and 2 in the instructions above)._


## Compatibility
* Be aware of built-in methods and properties of HTMLElement and its prototype chain.
  * [Node](https://developer.mozilla.org/en-US/docs/Web/API/Node) &larr;
    [Element](https://developer.mozilla.org/en-US/docs/Web/API/Element) &larr;
    [HTMLElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement)
* **WARNING**: Be aware that `autocomplete` for forms has browser compatibility issues.
  * [caniuse (autocomplete)](https://caniuse.com/#search=autocomplete)
  * [chromium bug (ignores autocomplete)](https://bugs.chromium.org/p/chromium/issues/detail?id=468153#c164) - _wontfix_
  * [chromium bug (valid use cases for autocomplete)](https://bugs.chromium.org/p/chromium/issues/detail?id=587466)
  * [whatwg (autofill)](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofill)

## Other Notes
TBD...