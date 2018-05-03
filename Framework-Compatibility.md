Even though HelixUI strives to remain platform-agnostic, we also want to build functionality in a way that provides the least resistance for integration into a consumer's technology stack. As such, you should avoid implementing any business logic into new functionality (no API calls, no permission/authorization logic, no URLs, etc.).

The frameworks we aim for the most compatibility are:

* [Vanilla HTML](#vanilla-html) (i.e., no framework)
* [Angular 1.x](#angular-1x)
* [React 15+](#react-15)
* [VueJS 2.x](#vuejs-2x)

Keep reading to learn more about framework compatibility issues and strategies to correct or work around them.

## Vanilla HTML
_(a.k.a. No framework)_
TBD

## Angular 1.x
TBD

## React 15+
* _TODO:_ Using `ref` to attach event listeners

## Vue 2.x
TBD

## Resources
* [Custom Elements Everywhere](https://custom-elements-everywhere.com/)
* [Bypass synthetic event system for Web Component events](https://github.com/facebook/react/issues/7901)  (facebook/react#7901)