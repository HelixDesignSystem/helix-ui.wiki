## Installing
```
npm install helix-ui
```

TBD...

<!--
TODO:

  - key points from Getting Started Guide
--> 


### Vendor-Copy
```
npm install --save-dev vendor-copy
```

TODO: check if you can copy an entire directory via `vendor-copy`


```
"vendorCopy": [
  {
    "from": "node_modules/helix-ui/node_modules/@webcomponents/webcomponentsjs/webcomponents-loader.js",
    "to": "public/assets/webcomponents-loader.js"
  },
  {
    "from": "node_modules/helix-ui/node_modules/@webcomponents/webcomponentsjs/bundles",
    "to": "public/assets/bundles"
  },
  {
    "from": "node_modules/helix-ui/dist/css/helix-ui.min.css",
    "to": "public/assets/helix-ui.min.css"
  },
  {
    "from": "node_modules/helix-ui/dist/js/helix-ui.min.js",
    "to": "public/assets/helix-ui.js"
  }
]
```


## Other Notes
TBD...