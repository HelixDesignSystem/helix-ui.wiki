# Demos
Audience
----- |
Consumers

Demos with code snippets are a useful way of communicating how to apply a concept to a user's application. As such, here are some guidelines when creating these demos.

## Avoid content that is not provided by HelixUI
Snippets should contain _code that a user can **copy &amp; paste** into their own code_.

* If you have to use content that isn't provided by HelixUI, make sure to point it out in the documentation.

## Cross-Link Between Related Components

*DO*
* Link to Grid from Layouts (and vice versa)
* Link to Box from Layouts (and vice versa)

*DON'T (confusing)*
* Link to Grid from Icons

## Cross-Link Between Related Custom Elements
*DO*
* Link to `<hx-panel>` from `<hx-panel-head>` (and vice versa)

*DON'T (confusing)*
* Link to `<hx-panel>` from `<hx-tooltip>`

## Cross-Link Between Custom Elements and Components
* Components should only link to custom elements that make up the component.
* Custom elements should only link to components that they are a part of.

*DO*
* Link to Panels component from `<hx-panel>` element.
* Link to `<hx-panel>` element from Panels component.

*DON'T (confusing)*
* Link to Box component from `<hx-panel>` element.
* Link to `<hx-panel>` element from Box component.