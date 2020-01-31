
## Installing
### Prerequisites

1. Latest stable NodeJS (for the `npm` command-line utility)

### Assumptions

_(all paths are relative to the root of the project directory)_

1. Web server assets live in `public/`
2. Application assets live in `public/assets/` (coded by you)
3. Vendor assets live in `public/vendor/` (coded by 3rd party)

### Instructions

#### 1. Install HelixUI

```shell
npm install helix-ui
```

#### 2. Install vendor-copy

[`vendor-copy`](https://www.npmjs.com/package/vendor-copy) allows you to automatically copy bundled assets to your project after `npm install`.

```
npm install vendor-copy
```

#### 3. Configure vendor-copy
Update your `package.json` to include the following configurations:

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

#### 4. Consuming Assets in your App

Follow the instructions in the "Getting Started" guide, starting from ["Consuming Assets"](https://helixdesignsystem.github.io/helix-ui/guides/getting-started/#consuming-assets) 
_(we've already handled steps 1 and 2 in the instructions above)._


## Other Notes
TBD...