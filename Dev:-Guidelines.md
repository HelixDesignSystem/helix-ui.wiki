## Follow Semantic Versioning
`<Major>.<Minor>.<Patch>[-<Revision>]` (as `YYYY.MM.DD-N`)
* **Major**: Breaking Change
  * A developer **_will need to modify_** their application code to consume new APIs.
* **Minor**: New Feature
  * Library assets should be backward-compatible with existing application code.
  * A developer _may need to modify_ their application code to address bug fixes shipped alongside new features.
* **Patch**: Bug Fixes
  * A developer _may need to modify_ their application code to address a correction in the library APIs.
* **Revision**: same-day bug fix _(optional)_
  * A developer _may need to modify_ their application code to address a correction in the library APIs.

## Keep it Generic
HelixUI should be built in a way that any element provided can be use in any web application.

* Avoid implementing Rackspace-specific business logic
  * No API calls
  * No Permission/Authorization logic
  * No URLs
  * etc.

