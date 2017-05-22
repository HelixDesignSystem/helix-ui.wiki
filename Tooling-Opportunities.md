# Tooling Opportunities

## Webpack

* [Getting Started with Webpack 2](https://blog.madewithenvy.com/getting-started-with-webpack-2-ed2b86c68783#.ti5a8odys)


#### `html-loader`
Basically, the HTML loader turns some HTML code:

```html
<p>Hello <img src="webpack.png" alt="Webpack"></p>
```

into a JavaScript module, like this:

```javascript
module.exports = "<p>Hello <img src=\"" + require("webpack.png") + "\\" alt=\"Webpack\"></p>";
```

The `src` attribute in the image is transformed into `require()` calls.

This is powerful when you want to build a content site (e.g. a blogging system) where you load your data from Markdown files. For example:

```javascript
const article = require('html!markdown-it!../docs/hello.md')
document.querySelector('#main-article').innerHTML = article
```

Using `html-loader`, it allows our images to be referenced relative to the Markdown file itself.

This is different from Jekyll, which [suggests](https://jekyllrb.com/docs/posts/#including-images-and-resources) that you put your image assets in a different folder and use template tags to make your Markdown code reference the image from the correct file.

```markdown
![My helpful screenshot]({{ site.url }}/assets/screenshot.jpg)
```
