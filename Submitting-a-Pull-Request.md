* [Licensing](#licensing)
* [Github Flow](#github-flow)
* [Commit Message Format](#commit-message-format)

---
Contributions to HelixUI are submitted through Pull Requests using the Github Flow workflow.

## Licensing
Pull requests that violate [[licensing rules|Home#licensing]] will not be accepted.

## Github Flow
* fork
* clone
* branch
* code
* commit
* push
* PR

## Commit Message Format
The following rules are inspired by the [AngularJS commit conventions](https://docs.google.com/document/d/1QrDFcIiPjSLDn3EL15IJygNPiHORgU1_OOAqWjiDU5Y/edit).

```bash
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
[<footer>]
```

### Allowed `<type>`
* feat _(feature)_
* fix _(correct bug)_
* docs _(documentation)_
* refactor _(code update without changing functionality)_
* test _(adding tests)_
* chore _(maintain)_

### Allowed `<scope>`
Scope can be anything that specifies the breadth of changes. For example:
* `*` - Applies to numerous features
* `HXElement` - Applies to the `HXElement` class
* `icons` - pertains to the SVG icons
* etc.

### `<subject>` Text
* Use imperative, present tense: "change" not "changed" or "changes"
* Don't capitalize first letter (sentence case)
* no dot/period at the end

### Message `<body>`
* Same as the subject, use imperative, present tense.
* Include motivation for the change and contrasts with previous functionality.

### Message `<footer>`
The footer is optional. Use the footer to record any of the following:

* Deprecations
  * ```DEPRECATED: `<hx-thingamabob>`, use `<hx-thingamajig>` instead```
* Breaking Changes
  * ```BREAKING: Deprecated `<hx-thingamabob>` removed.```
* Issue References
  * `Closes #1234`
* User Story References
  * `Closes JIRA-3456`
  * **Do not include full URL to user story.** The identifier is what matters.