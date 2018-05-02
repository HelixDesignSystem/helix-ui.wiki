**!! DRAFT !!**

This guide should help folks who wish to contribute to HelixUI.

## Setup
Install the necessary dependencies to start contributing.

_**Quick Start**_

1. [install yarn](https://yarnpkg.com/en/docs/install)
2. [[install test dependencies|Setup#testing-requirements]]
3. `yarn install` to install project dependencies
4. `yarn start` to begin working

[[Read more about setting up your development environment|Setup]]


## Tech Stack
Get familiar with the technologies used to build assets.

### Supported Browsers
HelixUI targets support for the following browsers:

* IE11
* Latest [Microsoft Edge](https://developer.microsoft.com/en-us/microsoft-edge/platform/status/)
* Latest [Google Chrome](https://www.chromestatus.com/)
* Latest [Firefox](https://platform-status.mozilla.org/)
* Latest [Safari](https://developer.apple.com/library/content/releasenotes/General/WhatsNewInSafari/Introduction/Introduction.html)

[Read more about supported browsers]()


### Polyfills
* Web Components
  * [webcomponentsjs](https://github.com/webcomponents/webcomponentsjs)
    * ShadyCSS
    * ShadyDOM
* Platform / Modern JavaScript
  * [polyfill.io](https://polyfill.io)*
    * This dependency is being phased out in favor of a smaller explicit polyfill provided by HelixUI. However, you can use the [source code](https://github.com/Financial-Times/polyfill-service/tree/master/packages/polyfill-library/polyfills) as a reference to add individual polyfills.

### Web Components
Web Component technologies provide a standard interface to encapsulate style, structure, and behavior with custom HTML elements. Web Components are comprised of 4 standard technologies.

1. HTML Templates
2. Custom Elements
3. Shadow DOM
4. HTML Imports* _(unused by HelixUI)_


[Read more about Web Components]()

### Testing
What good is writing code if you can't verify it works?

[Read more about testing]()


## Standards
Standards to follow when writing code.

### Common Standards
* Naming Conventions
* Spaces, not Tabs
* Line Length

### CSS Standards
* _TODO:_ investigate implementing [lesshint](https://github.com/lesshint/lesshint)


### HTML Standards
* _TODO:_ Investigate HTML Linting options

### JavaScript Standards
* Enforced by [ESLint](https://eslint.org/docs/rules/)


## Guides
Concepts to familiarize.

### Accessibility Guidelines

> The power of the Web is in its universality. Access by everyone regardless of disability is an essential aspect.
> 
> — Sir Tim Berners-Lee

When contributing to HelixUI, try to follow the three tenets.

1. Make it accessible
2. Make it pretty
3. Make sure the pretty didn't break accessibility

[[Read more about accessibility|Accessibility]]

### Compatibility Guidelines
Even though we strive to remain platform-agnostic, we should also build functionality in a way that provides the least resistance to a consumer's technology stack. The frameworks we aim for the most compatibility are:

1. Vanilla HTML (i.e., no framework)
2. React 15+
3. Angular 1.x
4. VueJS 2.x

[Read more about compatibility]()

### Writing Documentation


## Resources
Additional resources to help with development.

* [@intenttoship](https://twitter.com/intenttoship) - Announcements for features that browser manufacturers intend to ship
* [WebKit Status](https://webkit.org/status/) - Rendering engine used by Safari.
