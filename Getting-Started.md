The [PJS.Player][constructor] constructor takes 3 arguments

1. a css selector, an element, or a jQuery collection.
2. a [config][config] object. 
3. an [events][events] object.

#### Using the PJS.Player constructor
```javascript
var player = new PJS.Player(element, config, events);
// or:
var player = new PJS.Player($("selector")[0], config, events);
// or:
var players = new PJS.Player($("selector"),config,events);
// #("selector") is a collection, so passing it in will return
// an array of players.
```

[constructor]: http://p-js.github.io/docs/#!/api/PJS.Player