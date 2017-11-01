(a.k.a. **_"a11y"_**)

* [Web Component Checklist](https://www.paciellogroup.com/blog/2014/09/web-components-punch-list/)

## "I'm an Accessibility Consultant. Stop Hiring Me."
* [Read the article](https://www.joedolson.com/2016/01/im-an-accessibility-consultant-stop-hiring-me/)

  > The native focusable elements are buttons, inputs (of all types), and links. Links. **Not the `a` element**, but _links_. The only difference is in the presence of an `href` attribute. If the `a` element has a hyperlink reference, then it’s a link. If it doesn’t, it’s an anchor, and doesn’t receive focus in the tab order.

Link | Anchor
----- | -----
`<a href="#deep-link">Deep Link</a>` | `<a id="deep-link"></a>`
Receives focus in tab order. | No focus given.

## References
* [WAI-ARIA Authoring Practices](https://www.w3.org/TR/wai-aria-practices/)