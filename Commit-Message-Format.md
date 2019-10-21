* [Single-Line Message](#single-line-message)
* [Multi-line Message](#multi-line-message)
* [Commit Types](#commit-types)
* [Commit Body](#commit-body)
* [Commit Summary](#commit-summary)
* [Commit Footers](#commit-footers)

---
The following rules are based on [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/#summary).

## Single-Line Message
```sh
<type>[(<scope>)][!]: <summary>
```
1. **`<type>`**
    * type of commit (see below)
2. **`(<scope>)`** _(optional)_
    * scope of changes, wrapped in parentheses
    * _Do not leave parentheses empty!_
3. **exclamation point (`"!"`)** _(optional)_
    * indicates a breaking change (semver MAJOR)
4. **colon (`":"`)**
5. **single space (`" "`)**
6. **`<summary>`**
    * description of changes

## Multi-line Message
Expands on Single-Line message rules with the addition of an optional `<body>` and `<footers>`.

```sh
<type>[(<scope>)][!]: <summary>

[<body>]

[<footers>]
```
If the commit includes breaking changes, always add the exclamation point `"!"` to the header _in addition to_ providing a `BREAKING CHANGE` footer to add more details about the breaking changes.  This allows for quick scanning of `git log` output for commits that introduce breaking changes, in addition to providing details in the multi-line message.

## Commit Types
* **build**
    * update/modify build system and/or dependencies
* **chore**
    * any change that does not fit into any other type
* **docs**
    * changes to documentation _content_
* **feat** _(semver MINOR)_
    * add new functionality
* **fix** _(semver PATCH)_
    * patch bug/error
* **perf**
    * code changes that improve performance of consumed assets
* **_publish_**
    * **Do not use!** 
    * Reserved for build processes.
* **refactor**
    * code changes that neither fix a bug nor add a feature
* **saas**
    * changes to SAAS (Software as a Service) configurations
* **style**
    * code changes that do not modify algorithms
    * e.g., white space changes, linting corrections, etc.
* **test**
    * add missing tests or update existing tests

## Commit Summary
* Use imperative, _present_ tense
    * e.g., "change" instead of "changed" or "changes"
* do not capitalize first letter
* do not end with period

## Commit Body
* Same as the subject, use imperative, present tense.
* Include motivation for the change and contrasts with previous functionality.

## Commit Footers
The footer is optional. Use the footer to record any of the following:

### Deprecations
```
chore: deprecate hx-thingamabob

DEPRECATED: `<hx-thingamabob>`, use `<hx-thingamajig>` instead
```

### Breaking Changes
```
chore!: remove hx-thingamabob

BREAKING CHANGE: Remove deprecated `<hx-thingamabob>`
```

### Issue References
```
fix(css): issue 5678

Fixes #5678
```

```
feat: add requested feature

Closes #1234
```

### User Story References
```
build: update dependencies

Closes JIRA-910
```
* **Do not include full URL to user story.** The identifier is what matters.