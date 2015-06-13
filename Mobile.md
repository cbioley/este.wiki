For old touch devices, use https://github.com/ftlabs/fastclick.

http://developer.telerik.com/featured/300-ms-click-delay-ios-8/

```js
// in app.react.js
componentDidMount() {
  require('fastclick').attach(document.body);
}
```

