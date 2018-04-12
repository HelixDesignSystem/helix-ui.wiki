!!! DRAFT !!!

# HXElement API Reference

## Methods

### $emit()
```javascript
success = this.$emit(name, options)
```

* **success** {Boolean}
  * If `false`, an event listener has canceled the event via `event.preventDefault()`.
* **name** {String}
  * Name of the event to emit.
* **options** {Object}
  * _(optional)_ default: `{ bubbles: false, cancelable: true }`
  * Configuration object passed to [`dispatchEvent()`](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/dispatchEvent) which is used to construct a [CustomEvent](https://developer.mozilla.org/en-US/docs/Web/API/CustomEvent/CustomEvent).

###