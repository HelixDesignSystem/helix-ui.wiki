## Standards
TBD

## Modified ITCSS

[[https://github.com/rackerlabs/helix-ui/blob/wiki-assets/ITCSS-Cheatsheet.png|alt=ITCSS Cheatsheet]]

The design of this structure is to allow for CSS specificity to gradually 
increase as you read the CSS from top to bottom.

### 1. Configuration
* **CSS Imports**
  * Must be at the very top of the file to work properly across browsers.
* **Global Variables** (LESS or CSS variables)
  * Color Palette
  * Fonts
  * Spacing
  * etc.

_example:_
```less
/* LESS Variables */
@border-radius: 2px;
@font-size: 16px;
@red-900: #d32f2f;
/* ... */

/* CSS Variables */
:root {
  --red-900: @red-900; // Generated CSS: "--red-900: #d32f2f;"
  /* ... */
}
```

### 2. Mixins
Declared immediately after variables to provide quick creation of CSS styles.

_example:_
```less
.rounded-top() {
  border-top-left-radius: @border-radius;
  border-top-right-radius: @border-radius;
}
```

### 3. Resets
Levels the playing field across browsers.

_example:_
```less
html {
  box-sizing: border-box;
}
*,
*::before,
*::after {
  box-sizing: inherit;
}
```

### 4. Base
CSS to define basic appearance of unclassified elements to come.

* **Element Selectors ONLY**
* **No Class Selectors**

_example:_
```
html {
  font-family: 'Roboto', sans-serif;
  font-size: @font-size;
}
```

### 5. Components
Though much of the styling for many custom elements will be embedded into their
individual ShadowDOM, LightDOM styling may still be necessary.

Components that will not be made into custom elements will still have CSS defined
using the BEM naming convention in this layer.

* **Class Selectors ONLY**
* **NO Element Selectors**

### 6. Helpers
CSS classes to aid consumers in building their site.

* **Class Selectors ONLY**
* **NO Element Selectors**

_example:_
```less
.text-left { text-align: left; }
.text-right { text-align: right; }
.text-center { text-align: center; }
```

### 7. Overrides
There will be times where we'll need to use `!important` (though it should be 
extremely limited). This layer is where you'd add such styling.

* This is the **ONLY** level where `!important` should be seen.


## Theming API
(in progress)

### ProMo
* **Pro**perty
  * `--borderColor`
* **Mo**difier
  * `--borderColor--hover`

### Guidelines
* Use lowerCamelCase of CSS property name
  * `backgroundColor` not `background-color`
* Use Attribute if 
* Use Modifier for different states
  * Omit for default state
  * `--backgroundColor--hover`, `--backgroundColor--focus`, `--backgroundColor--active`

```less
:root {
  --backgroundColor: black;
  --backgroundColor--hover: blue;
  --backgroundColor--active: navy;
  --backgroundColor--active-focus: cyan;
}
```