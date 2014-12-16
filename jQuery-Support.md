#### jQuery/Zepto support

Main benefits:
- Tie into [placeholder](#b3) mark up and create the player when the placeholder is clicked.
- Use jQuery style event handlers and method invokations.

##### Events
Events work similar to hooking into a `PJS.Player` instance. Except you bind like so:
```javascript
// you bind off the jQuery-wrapped placeholder element.
$().bind("PJS:ready", callback);
```
Also, your callback will be different. It will be a jQuery callback: the first arguement will be the jQuery event, and the second will be the `PJS.Player` [events object](#b2).

##### Methods
Methods can be triggered by calling `trigger` on a jQuery collection.
```javascript
// you trigger off the jQuery-wrapped placeholder element.
$().trigger("PJS:pause");
$().trigger("PJS:playIndex",[1,10]); // Pass arguments as an array.
```