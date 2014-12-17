#### Implementations

You will get a specific implementation based on your context (user agent, pmt settings, referrer, etc.), when [requesting the library](Loading-the-PJS-Library) from the `http://media.mtvnservices.com/pjs/` route. Each implementation shares the same API, 
and they are all created the same way. There are differences in capabilities (see [Implementations](Implementations). 

#### Using the PJS.Player constructor

The [PJS.Player][constructor] constructor takes 3 arguments

1. a css selector, an element, or a jQuery collection.
2. a [config][config] object. 
3. an [events][events] object.

```javascript
var player = new PJS.Player(element, config, events);
// or:
var player = new PJS.Player($("selector")[0], config, events);
// or:
var players = new PJS.Player($("selector"),config,events);
// #("selector") is a collection, so passing it in will return
// an array of players.
```

#### Placeholders
A placeholder is markup defined by you that will take the place of the player until the placeholder is clicked. This allows you to create a lighter version of the poster screen, and delay a video player download to improve the load time of the page.

###### Placeholder markup and data attributes

A play button image will be layered over the img below when PJS loads.
When the placeholder is clicked, a `PJS.Player` will be created.

```html
<div class="pjs" data-contentUri="mgid:uma:videoTest:mtv.com:490777" data-auto-create>
    <img src="http://pjs-production.elasticbeanstalk.com/placeholder/mgid:uma:videoTest:mtv.com:490777"
    width="640" height="360">
</div>
```
For all data attributes see: [Date Attributes](https://github.com/p-js/docs/wiki/Data-attributes).

To interact with a player created in this fashion, use a [`_pjsPlayerReady` callback](https://github.com/p-js/docs/wiki/Player-Created-Callback).
[constructor]: http://p-js.github.io/docs/#!/api/PJS.Player