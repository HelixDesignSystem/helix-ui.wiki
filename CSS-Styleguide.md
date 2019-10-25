**!! IN PROGRESS !!**

* [Quick Reference](#quick-reference)
* [Standards](#standards)
* [Best Practices](#best-practices)

## Quick Reference

### REQUIRED
1. Spaces, not tabs
2. Two (2) spaces per indent
3. Unix line breaks (`\n`)
4. Max line length: `120`
5. Always double-quote strings
6. Anything that _can_ be quoted _should_ be quoted
7. Always write case-insensitive syntax in lowercase
    * selectors, declarations, keywords, hex colors, units, etc.
8. No inline blocks
    1. Open block on _same_ line as the last selector
    2. Close block on line _after_ last declaration
9. One (1) declaration/rule per line
    * Never on the same line as a selector
10. One (1) selector per line
11. Exclude unit for `0` values
12. Always prefix helper classes with `hx` using `hxLowerCamelCase` notation
13. One (1) space _after_ colon (no space _before_)
14. One (1) space _after_ comma (no space _before_)
15. No trailing space at end of lines
16. Always include final newline at end of source
17. Never begin source files with a blank line

### Recommended
1. Alphabetize declarations within each block
2. Avoid inlining multiple selectors in a selector list
3. Arrange `@import` statements before _all_ other content in generated CSS
4. Use shorthand properties with caution

<!--
[1][2] 
    indentation
[7]
    at-rule-name-case
    color-hex-case
    function-name-case
    media-feature-name-case
    property-case
    selector-type-case
    unit-case
    value-keyword-case
[8]    
    [8.1]
        block-opening-brace-newline-after
        block-opening-brace-space-after
        block-opening-brace-space-before
    [8.2]
        block-closing-brace-newline-after
        block-closing-brace-newline-before
        block-closing-brace-space-before
[9]
    declaration-block-semicolon-space-after
    declaration-block-semicolon-space-before
-->

## Standards
<!-- TODO: Standards TOC -->

### Colon Spacing
1. no space _before_ colon
2. one (1) space _after_ colon

<!--
[1] media-feature-colon-space-before
[2] media-feature-colon-space-after
-->

_Example:_

```css
/* PASS */
@media (min-width: 900px) { }
:root {
    --hxCustom-prop1: foobar;
    font-size: 16px;
}

/* FAIL */
@media (min-width:900px) { }
@media (min-width :900px) { }
@media (min-width : 900px) { }
:root {
    --hxCustom-prop1:foobar;
    --hxCustom-prop2 :foobar;
    --hxCustom-prop3 : foobar;
    font-size:16px;
    font-size :16px;
    font-size : 16px;
}
```

### Operator Spacing
1. one (1) space _before_ operator
2. one (1) space _after_ operator
3. Attribute selector operators should never have space around them

<!--
[1]
    media-feature-range-operator-space-before
    function-calc-no-unspaced-operator
    declaration-colon-space-before
[2]
    media-feature-range-operator-space-after
    declaration-colon-space-after
[3]
    selector-attribute-operator-space-after
    selector-attribute-operator-space-before
-->

_Example:_

```css
/* PASS */
@media (width >= 600px) { }
input[type="number"] { }

/* FAIL */
@media (width>=600px) { }
@media (width >=600px) { }
@media (width>= 600px) { }

input[type= "number"] { }
input[type ="number"] { }
input[type = "number"] { }
```


### List Spacing
1. no space _before_ comma
2. one (1) space _after_ comma

<!--
[1]
    function-comma-space-before
    selector-list-comma-space-before
    value-list-comma-space-before
    media-query-list-comma-space-before
    function-comma-newline-before
    selector-list-comma-newline-before
    value-list-comma-newline-before
    media-query-list-comma-newline-before
[2]
    function-comma-space-after
    selector-list-comma-space-after
    value-list-comma-space-after
    media-query-list-comma-space-after
    function-comma-newline-after
    selector-list-comma-newline-after
    value-list-comma-newline-after
    media-query-list-comma-newline-after
-->

_Example:_

```css
/* PASS */
.foo {
    background-image: linear-gradient(90deg, transparent, #ffffff);
}

/* FAIL */
.foo {
    background-image: linear-gradient(90deg,transparent,#ffffff);
    background-image: linear-gradient(90deg ,transparent ,#ffffff);
    background-image: linear-gradient(90deg , transparent , #ffffff);
}
```


#### Quotes and Strings
1. All quoted values should use double-quotes
2. Anything that _can_ be quoted _should_ be quoted
    * e.g., url() paths, attribute selector values, non-keyword font families, etc.
3. Strings should never be multi-line

<!--
[1]
    string-quotes
[2]
    font-family-name-quotes
    function-url-quotes
    selector-attribute-quotes
[3]
    string-no-newline
-->

_Example:_

```css
/* PASS */
@import url("https://example.com/styles.css");
input[type="number"] { 
    font-family: "Helvetica", sans-serif;
}
.foobar::before {
  content: "Foobar: ";
}

/* FAIL - no quotes */
@import url(https://example.com/styles.css);
input[type=number] {
    font-family: Helvetica, sans-serif;
}
.foobar {
    grid-template-areas: foo bar;
}
.foobar::before {
  content: Foobar: ;
}

/* FAIL - wrong quotes */
@import url('https://example.com/styles.css');
input[type='number'] {
    font-family: 'Helvetica', sans-serif;
}
.foobar {
    grid-template-areas: 'foo' 'bar';
}
.foobar::before {
  content: 'Foobar: ';
}

/* FAIL - multi-line string */
.foobar::before {
  content: "Foo\nBar:";
}
```

### @keyframes
1. do not use `!important` within keyframes
    * restricts reuse
    * not supported in all browsers
    * can result in unexpected behavior
2. prefix keyframe names with `hx-`
    * avoids conflicts with 3rd-party styles

<!--
[1]
    keyframe-declaration-no-important
[2]
    keyframe-name-pattern
-->

_Example:_

```css
/* PASS */
@keyframes hx-spin {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}

/* FAIL */
@keyframes spin {
  0% {
    transform: rotate(0deg) !important;
  }
  100% {
    transform: rotate(360deg) !important;
  }
}
```

#### @media Queries
1. do not use `max-width` in media queries
    * encourages mobile-first development
2. do not use vendor-prefixed features
    * prevents incompatibilities from browser updates 



### Custom Properties
(_a.k.a. CSS Variables_) Not all browsers support custom properties, so you'll need to make sure you have a fallback property for legacy browsers.

IE    | Edge  | Chrome | Safari | Firefox | Opera
----- | ----- | ------ | ------ | ------- | -----
n/a   | 15+   | 49+    | 9.1+   | 31+     | 36+

```css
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

### Numbers
1. Exclude leading zeros
2. Exclude trailing zeros
3. Maximum precision in the thousandths
    * Pass: `1.125em`
    * Fail: `1.1245em`


### Blacklisted Units
The following units are blacklisted and shouldn't be used.

* `cm`
* `ex`
* `in`
* `mm`
* `pc`
* `pt`


<!-- ### Colors -->
<!--
color-hex-length
color-named
color-no-invalid-hex
-->

<!-- ### Comments -->
<!--
comment-no-empty
comment-whitespace-inside
-->

<!-- ### Declarations -->
<!--
declaration-bang-space-after
declaration-bang-space-before
declaration-block-no-duplicate-properties
declaration-block-no-shorthand-property-overrides
declaration-block-semicolon-newline-after
declaration-block-semicolon-newline-before
declaration-block-single-line-max-declarations
declaration-block-trailing-semicolon
declaration-colon-newline-after
-->

<!-- ### Fonts -->
<!--
font-family-no-duplicate-names
font-family-no-missing-generic-family-keyword
font-weight-notation
-->

<!-- ### Functions -->
<!--
function-whitespace-after
-->

<!-- #### Avoid Unnecessary Blank Lines -->
<!--
at-rule-empty-line-before
block-closing-brace-empty-line-before
comment-empty-line-before
custom-property-empty-line-before
declaration-empty-line-before
function-max-empty-lines
max-empty-lines
no-empty-first-line
rule-empty-line-before
selector-max-empty-lines
value-list-max-empty-lines
-->

<!-- ### Selector Spacing -->
<!--
selector-attribute-brackets-space-inside
-->


## Best Practices
The following guidelines are not required but are highly recommended.

<!-- TODO: TOC -->

### Use Shorthand Properties with Caution
Although CSS shorthand properties are useful to reduce the size of compiled assets, 
related properties may get defaulted to a value that is undesirable.

* [Shorthands have long effects](https://mxb.dev/blog/the-css-mindset/#h-shorthands-have-long-effects)
* Double-check expanded properties being set by CSS shorthand
    * `background: lime;` isn't the same as `background-color: lime;`