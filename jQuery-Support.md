#### jQuery/Zepto support

> This is a style preference, but does offer the advantage of not having a global "player" variable. However, there are a lot of ways you can structure your app so you don't have 
a global player(s) variable.

Main benefit:
- Use jQuery style event handlers and method invocations.

##### Events
Events work similar to hooking into a `PJS.Player` instance. Except you bind like so:
```javascript
// you bind off the jQuery-wrapped placeholder element.
$(".pjs").bind("pjs:ready", callback);
```
Also, _your callback will be different_. It will be a **jQuery callback**: the first argument will be the jQuery event, and the second will be the `PJS.Player` [events object](http://p-js.github.io/docs/#!/api/PJS.Events).

##### Methods
Methods can be triggered by calling `trigger` on a jQuery collection.
```javascript
// you trigger off the jQuery-wrapped placeholder element.
$(".pjs").trigger("pjs:pause");
$(".pjs").trigger("pjs:playIndex",[1,10]); // Pass arguments as an array.
```