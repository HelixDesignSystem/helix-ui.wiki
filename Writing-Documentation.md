# Authoring Documentation
Documentation is built using a home-grown process that makes use of Nunjucks, templates, and some variables.

```jinja
{{variableName}}
{% nunjuck-tag %}
{# nunjuck comment #}
```

## Variables
Variable | Description | Type
----- | ----- | -----
**_** | Lodash | Lodash
**site** | [Site Context](#site-context) | Object
**data** | [Data Context](#data-context) | Object
**page** | [Page Context](#page-context) | Object

### Site Context
(**`site.*`**) Information defined in the `site` key of the configuration defined in `_config.js`.

### Data Context
(**`data.*`**) Data loaded in from the `source/_data/*.yml` files.
Currently, the following keys are present:

Variable | Description | Type
----- | ----- | -----
**nav** | Navigation Information Hierarchy | Object
**icons** | List of available icon types | Array(String)

### Page Context
(**`page.*`**) Frontmatter data is also combined with this context.

Variable | Description | Type
----- | ----- | -----
**raw** | Raw content of the page markup (including frontmatter) | string
**path** | URL Path to the current page | string
**updated** | `mtime` of page | Moment