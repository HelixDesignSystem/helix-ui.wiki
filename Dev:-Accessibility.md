Audience
----- |
Contributors

## The Three Tenets

1. Make it accessible
2. Make it pretty
3. Make sure the pretty didn't break accessibility


## Resources
* [WAI-ARIA Authoring Practices (W3C)](https://www.w3.org/TR/wai-aria-practices/)
* [ARIA Techniques (MDN)](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Techniques)
* [Web Component Checklist (The Paciello Group)](https://www.paciellogroup.com/blog/2014/09/web-components-punch-list/)

## Language
The absolute first thing you should define is the `lang` HTML attribute on the `<html>` tag. This attribute provides configuration of screen readers to read content in the appropriate accent and pronunciation (aiding in accessibility).

## Custom Keyboard Interaction
There are two pieces to keyboard interaction: Navigation and Activation.

### Keyboard Navigation
Keyboard navigation is added via the `tabindex` HTML attribute, if the element doesn't have native tab ordering (see [Native Focusable Elements](#native-focusable-elements)).

value | result
----- | ------
-1    | remove from tab order (still programmatically focusable)
0     | add to tab order

The following CSS should be applied to prevent the visual focus outline for items that are programmatically focused.

```less
[tabindex="-1"] {
  outline: none;
}
```

### Keyboard Activation
For activation functionality (interacting with elements on the page), the "Enter" and "Spacebar" keys should trigger the same functionality as a mouse click. This applies to most interactions, but not all. Use your best judgement.

## Screen Readers
The following attributes are necessary to add proper screen reader support.

property | description
----- | -----
`role` | Describes behavior of an element
`aria-label` | Sets the text to be spoken by the screen reader.
`aria-labeled-by` | Points to one or more elements that describe the current element.


## Native Focusable Elements
* Buttons (`<button>`, `<input type="button">`)
* Inputs (`<input>`, `<textarea>`)
* Links (`<a href="...">`)
  * **Must have `[href]` to be a _link_**
  * Without `[href]` it's an _anchor_ and does not received focus in tab order.

Link | Anchor
----- | -----
`<a href="#deep-link">Deep Link</a>` | `<a id="deep-link"></a>`
Receives focus in tab order. | No focus given.

## Configuring Mac for Keyboard Navigation
Certain browsers use the Mac system settings to apply keyboard navigation accessibility. To enable full keyboard navigation, enable the Keyboard setting shown in the image below.

[[https://github.com/rackerlabs/helix-ui/blob/wiki-assets/MacOS-Keyboard-a11y.png|alt=MacOS keyboard settings]]
