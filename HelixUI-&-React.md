
## Installing
### Prerequisites

1. Latest stable NodeJS (for the `npm` and `npx` command-line utilities)

### Assumptions

_(all paths are relative to the root of the project directory)_

1. Your app was bootstrapped via [`create-react-app`](https://create-react-app.dev/)
2. Your app is a greenfield app (brand new codebase)
3. Vendor assets live in `public/vendor/` (coded by 3rd party)

### Instructions

#### 1. Install NPM Assets

```shell
npm install helix-ui vendor-copy
```

* [`vendor-copy`](https://www.npmjs.com/package/vendor-copy) allows you to automatically copy bundled assets to your project after `npm install`.


#### 2. Configure package.json

##### 2.1 - Modify `package.json`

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

##### 3.1 - Modify `public/index.html`

Add the following to the bottom of the `<head>` element:
```html
<!-- Required for HelixUI to function in older browsers -->
<script src="%PUBLIC_URL%/vendor/webcomponents-loader.js"></script>
```

##### 3.2 - Modify your `src/index.js` to bring in HelixUI assets.

```javascript
/* ... */

import 'helix-ui/dist/css/helix-ui.min.css';
import HelixUI from 'helix-ui';

/* ... */

HelixUI.initialize().then(() => {
  ReactDOM.render(/* ... */);
});

/* ... */
```


## Other Notes
In addition to items listed below, please read the ["React Compatibility"](https://helixdesignsystem.github.io/helix-ui/guides/react-compatibility/) guide for more information.

TBD...