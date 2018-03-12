Audience
----- |
Contributors

## Common

### Naming Conventions
To ensure maximum compatibility with 3rd party libraries, we must prefix all definitions with `hx` or `Hx`.

&nbsp; | Format | Example
----- | ----- | -----
**HTML Element** | `hx-kebab-case` | `hx-checkbox`, `hx-icon`, etc.
**Javascript Class** | `HxUpperCamelCase` | `HxCheckbox`, `HxIcon`, etc.
**CSS Class** | `.hxLowerCamelCase` | `.hxSuccess`, `.hxSpan-12`, `.hxFilled`, etc.

#### Custom Element Names
Based on observation, consumers find it more natural to type `<hx-parent-child>` rather than `<hx-parentchild>`.

_Recommended:_
```html
<hx-parent>
  <hx-parent-child>...</hx-parent-child>
</hx-parent>
```

_Avoid:_
```html
<hx-parent>
  <hx-parentchild>...</hx-parentchild>
</hx-parent>
```

### Use Spaces, Not Tabs
For consistency, use spaces instead of tabs for indentation.

* Do not mix tabs and spaces


### Line Length
Preferred | Maximum
----- | -----
80 chars | 120 chars

* 80 characters or less is preferred
* 120 characters is absolute maximum line length
* **Hyperlink URLs** are the only exception to this rule.
  * They can exceed 120 characters and must not be broken or separated

## Language Specific

* [[Javascript Styleguide|Dev: Javascript Styleguide]]
* [[HTML Styleguide|Dev: HTML Styleguide]]
* [[CSS Styleguide|Dev: CSS Styleguide]]