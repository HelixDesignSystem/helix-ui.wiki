Audience
----- |
Contributors

## Resources
* [WAI-ARIA Authoring Practices (W3C)](https://www.w3.org/TR/wai-aria-practices/)
* [ARIA Techniques (MDN)](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/ARIA_Techniques)
* [Web Component Checklist (The Paciello Group)](https://www.paciellogroup.com/blog/2014/09/web-components-punch-list/)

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

