#### jQuery/Zepto support

> This is a style preference, but the most popular reason to use it has been
to avoid having a global "player" variable and instead triggering off the `$(".pjs")` 
jQuery collection. Since `$` is usually accessible by most parts of the page, 
it's a shortcut to just finding a way to sharing a reference to a normal [PJS.Player](http://p-js.github.io/docs/#!/api/PJS.Player)
instance. Overall, not recommended.  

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