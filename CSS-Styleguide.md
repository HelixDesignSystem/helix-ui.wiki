**!! IN PROGRESS !!**

## Quick Reference
_(the most useful things to know)_

TBD

## Standards

### General

#### Lowercase Syntax
Use lowercase spelling where character casing is flexible.  Strings and values may require specific casing in certain circumstances, but the vast majority of syntax should be lowercase. 

* at-rule-name-case
* color-hex-case
* function-name-case
* media-feature-name-case
* property-case
* selector-type-case
* unit-case
* value-keyword-case

(
[at-rule-name-case](https://stylelint.io/user-guide/rules/at-rule-name-case),
[](https://stylelint.io/user-guide/rules/),
[](https://stylelint.io/user-guide/rules/),
[](https://stylelint.io/user-guide/rules/),
[](https://stylelint.io/user-guide/rules/),
[](https://stylelint.io/user-guide/rules/),
[](https://stylelint.io/user-guide/rules/),
)

#### 2 spaces per indent
Use 2 spaces per soft "tab". Leading spaces at the beginning of lines should never be an odd number.

([indentation](https://stylelint.io/user-guide/rules/indentation))

#### TBD

* length-zero-no-unit
* linebreaks
* max-empty-lines
* max-line-length
* no-empty-first-line
* no-empty-source
* no-eol-whitespace
* no-extra-semicolons
* no-missing-end-of-source-newline
* property-no-unknown
* rule-empty-line-before
* shorthand-property-no-redundant-values
* string-no-newline
* string-quotes
* unit-blacklist
* unit-no-unknown


### Blocks
* block-closing-brace-empty-line-before
* block-closing-brace-newline-after
* block-closing-brace-newline-before
* block-closing-brace-space-before
* block-opening-brace-newline-after
* block-opening-brace-space-after
* block-opening-brace-space-before

### Selectors
* selector-attribute-brackets-space-inside
* selector-attribute-operator-space-after
* selector-attribute-operator-space-before
* selector-attribute-quotes
* selector-list-comma-newline-after
* selector-list-comma-newline-before
* selector-list-comma-space-after
* selector-list-comma-space-before
* selector-max-empty-lines
* selector-type-no-unknown (with the exception of `hx-*` elements)

### Values
* value-list-comma-newline-after
* value-list-comma-newline-before
* value-list-comma-space-after
* value-list-comma-space-before
* value-list-max-empty-lines

### at-rules
* at-rule-empty-line-before
* at-rule-semicolon-newline-after
* no-duplicate-at-import-rules

#### @keyframes
* keyframe-declaration-no-important
* keyframe-name-pattern (must be prefixed with "hx-" to avoid conflicts)

#### @media
* media-feature-colon-space-after
* media-feature-colon-space-before
* media-feature-name-blacklist (encourages mobile-first media queries)
* media-feature-name-no-unknown
* media-feature-name-no-vendor-prefix
* media-feature-parentheses-space-inside
* media-feature-range-operator-space-after
* media-feature-range-operator-space-before
* media-query-list-comma-newline-after
* media-query-list-comma-newline-before
* media-query-list-comma-space-after
* media-query-list-comma-space-before

### Colors
* color-hex-length
* color-named
* color-no-invalid-hex

### Comments
* comment-empty-line-before
* comment-no-empty
* comment-whitespace-inside

### Custom Properties
* custom-property-empty-line-before

(_a.k.a. CSS Variables_) Not all browsers support custom properties, so you'll need to make sure you have a fallback property for legacy browsers.

IE    | Edge  | Chrome | Safari | Firefox | Opera
----- | ----- | ------ | ------ | ------- | -----
n/a   | 15+   | 49+    | 9.1+   | 31+     | 36+

```less
.hxFoobar {
  /* Fallback Styles (legacy browsers) */
  background-color: gray;

  /* Modern Styles (modern browsers) */
  /* overrides above, legacy browsers ignore it */
  background-color: var(--background-color, gray);
}
```

Alternatively, you could start with the fallback and use a `@supports` query to apply CSS Custom Properties.
_(The custom property and value used in the query just needs to be valid CSS and doesn't need to match the exact custom property and value.)_

```css
/* Fallback Styles */
.hxFoobar {
  background-color: gray;
}

/* Modern Styles */
@supports (--modern: true) {
  .hxFoobar {
    background-color: var(--background-color, gray);
  }
}
```

### Declarations
* declaration-bang-space-after
* declaration-bang-space-before
* declaration-block-no-duplicate-properties
* declaration-block-no-shorthand-property-overrides
* declaration-block-semicolon-newline-after
* declaration-block-semicolon-newline-before
* declaration-block-semicolon-space-after
* declaration-block-semicolon-space-before
* declaration-block-single-line-max-declarations
* declaration-block-trailing-semicolon
* declaration-colon-newline-after
* declaration-colon-space-after
* declaration-colon-space-before
* declaration-empty-line-before

### Fonts
* font-family-name-quotes
* font-family-no-duplicate-names
* font-family-no-missing-generic-family-keyword
* font-weight-notation

### Functions
* function-calc-no-invalid
* function-calc-no-unspaced-operator
* function-comma-newline-after
* function-comma-newline-before
* function-comma-space-after
* function-comma-space-before
* function-linear-gradient-no-nonstandard-direction
* function-max-empty-lines
* function-parentheses-newline-inside
* function-parentheses-space-inside
* function-url-quotes
* function-whitespace-after

### Numbers
* number-leading-zero
* number-max-precision
* number-no-trailing-zeros



--------------------


## Standards
- [ ] TODO: separate each bullet point into its own section

* 2 spaces per indent. No tabs.
* CSS imports before all other content in stylesheet (including banner comments)
* Always quote URLs and attribute values.
* Always use double-quotes (matches HTML)
* No unit for `0` values.
* one selector per line
* one property per line
  * never on same line as a selector
* open block on same line as last selector
* close block on line after last property in block
* one space after colon. no space before.
* one space after comma. no space before.
* alphabetize property names
* Always prefix classes with `hx` using `hxLowerCamelCase` notation

## Use Shorthand Properties with Caution
Although CSS shorthand properties are useful to reduce the size of compiled assets, related properties may get defaulted to a value that is not desirable.

* [Shorthands have long effects](https://mxb.dev/blog/the-css-mindset/#h-shorthands-have-long-effects)
* Double-check expanded properties being set by CSS shorthand
  * `background: lime;` isn't the same as `background-color: lime;`

## Custom Properties


## Modified ITCSS
**draft**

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

### Custom Property Naming Convention
**E**lement + **P**roperty + **M**odifier (EPM)

Naming should follow one of the following formats:

```sh
--hxPropName: value;
--hxPropName--modifier: value;
--hxElementName-propName: value;
--hxElementName-propName--modifier: value;
```

1. **Prefix**
    * always use `--hx` prefix to avoid naming conflicts with 3rd party CSS
2. _Element_ (optional)
    * always `UpperCamelCase`
    * always followed by a single hyphen (`-`) to separate from Property
3. **Property**
    * `lowerCamelCase` when Element present
        * e.g., `backgroundColor`, `borderColor`, `boxShadow`, etc.
    * otherwise `UpperCamelCase`
        * e.g., `BackgroundColor`, `BorderColor`, `BoxShadow`, etc.
4. _Modifier_ (optional)
    * always lead with double hyphen (`--`)
    * always `lowerCamelCase`
    * useful to differentiate states
        * omit for default state
        * e.g., `--hover`, `--focus`, `--active`, etc.

**SEEK:** 👍 

```css
:root {
  --hxBackgroundColor: black;
  --hxBackgroundColor--hover: blue;
  --hxBackgroundColor--active: navy;
  --hxBackgroundColor--active-focus: cyan;
}
```

**AVOID:** 👎 
```css
hx-thing {
  /* may conflict with 3rd party CSS */
  --backgroundColor: black; 

  /* confusing prefix + prop capitalization */
  --hxbackgroundColor--hover: blue; 

  /* too BEM-like and doesn't adhere to '-' delimiter */
  --hxThing__backgroundColor: white;
}
```


# OTHER
* [Mobile First Media Queries](https://css-tricks.com/logic-in-media-queries/#article-header-id-6)

**DO**
```less
hx-custom-element { 
  // No other way around this. This is vanilla CSS. ^_^
}

.hxModifier { 
  /* 
    All CSS classes should act as modifiers to their applied element. 
    If you need something to differentiate a modifier from a block, 
    chances are you need to create a custom element.
  */ 
}
```

**DON'T**
```less
.hx-block-element { 
  // Too similar to kebab-case-element selector
}

.hxBlockElement { 
  // You likely need a custom element.
}

.hxBlockElement--modifierClass { 
  /* 
    Class is too verbose, bloats HTML 
  */
}
```

