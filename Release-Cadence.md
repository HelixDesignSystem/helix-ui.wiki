**TODO: Move to internal Wiki**

Audience
----- |
Consumers

In order to release at a speed that is required by outside developers and to reduce overhead by our development team, the following release cadence will be used to deliver meaningful updates to HelixUI in a consistent and timely fashion.

## Patch Release

* **WHEN**: Immediately after fix merged into `master` branch
* **WHAT**
  * **Critical Bug**: bug prevents user from completing critical tasks
  * **Security Fix**: functionality needed to protect sensitive information and prevent malicious intent

## Minor Release

* **WHEN**: 1st Wednesday of our 2-week sprints
  * _no more than once every two weeks_
  * _ship completed work from previous sprint_
  * _not guaranteed to happen every sprint_
* **WHAT**
  * **Non-Critical Bug**: bug does not prevent user from completing critical task, but is detrimental to the user experience
  * **Features**: new functionality that is backward compatible with existing functionality
  * **Deprecation Warnings**: communicate intent to remove functionality that is no longer needed (see [Deprecation Strategy](#deprecation-strategy))

## Major Release
_Will not take effect until `v1.0.0` is released._

* **WHEN**: 1st Wednesday of the first Q3 sprint
* **WHAT**
  * **API Changes**: updates that break pre-existing functionality
    * _consuming developers will need to update their applications_
  * **Deprecation Removal** (See [Deprecation Strategy](#deprecation-strategy))
* **WHY**
  * Keep up with platform capabilities
  * Removing dead weight

# Deprecation Strategy

* Deprecated items will not gain new functionality; they'll only receive bug fixes.
* All deprecations will remain in HelixUI for 1 major release. 
  * _allows for 12-24 months of advanced notice to consuming developers_


Deprecate In | Remove In
----- | -----
1.x | 3.0
2.x | 4.0
3.x | 5.0
... | ...

# 0.x
The 0.x versions are meant to provide room for HelixUI developers to experiment and stabilize APIs. As such, breaking changes are highly likely to happen in minor releases (e.g. `0.2.0` may contain breaking changes as compared to `0.1.x`).