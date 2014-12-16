> This is a work in progress

The PJS library provides a unified way to embed and use different video players. The latest player is called EdgePlayer. PJS also provides support for Player Prime and the Legacy HTML5 Player which are created with what was referred to as the Embed API.

- [Builds](#a0)
- [Docs][docs]
- [Version History](http://github.com/p-js/docs/wiki/Version-History)
- [Loading](#a1)
- [Getting Started](#a2)
    - [config](#b1)
    - [events](http://github.com/p-js/docs/wiki/Events)
    - [placeholders](#b3)
- [Building and testing](#a3)
- [Advanced usage](#a4)
    - [Defining defaults](#a4-1)
    - [PJS.addCallback](#a4-2)
    - [PJS.onPlayer](#a4-3)
    - [jQuery/Zepto Support](#a4-4)

<a name="a2"/>
## Getting Started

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

<a name="b1"/>
#### Config object
The most common properties that you'll use are width, height and uri. See [here][config] for more.

<a name="b3"/>
#### Placeholders
A placeholder is markup defined by you that will take the place of the player until the placeholder is clicked. This allows you to create a lighter version of the poster screen, and delay a video player download to improve the load time of the page.

###### Placeholder markup
A play button image will be layered over the img below by the embed api. 
When the placeholder is clicked, an `PJS.Player` will be created.

```html
<div class="PJS" data-contentUri="mgid:uma:video:mtv.com:661024">
    <img src="http://mtv.mtvnimages.com/uri/mgid:uma:video:mtv.com:661024?width=640&height=360"
    width="640" height="360">
</div>
```
###### Placeholder configuration
The configuration for the `PJS.Player` will come from [PJS.defaultConfig](#a4-1), and from the [data attributes](#a2-1) defined on the placeholder itself. The data attributes will override the config values.

###### Placeholder invokation
The placeholder code is invoked by calling player() on a collection of jQuery elements. Using the markup defined above, the call would look like this:
```javascript
    $(".PJS").player();
```
###### Empty Placeholder
If `$(".PJS").player();` is invoked, and the placeholder has no children, a player will be created immediately.
```html
<div class="PJS" data-contentUri="mgid:uma:video:mtv.com:661024">
</div>
```

See [jQuery/Zepto support](#a4-4) for more on this.

<a name="a3"/>
## Building and testing.
After cloning, from the project root run:
```bash
$ npm install
```

This will install all the dependencies.

To build the project run: 
```bash
$ grunt
```
To have the project build when ever you change the code 
```javascript
$ grunt watch
```
(More on [grunt](https://github.com/cowboy/grunt))

To run the Embed API test page open `test/index.html` in the browser.

<a name="a4"/>
## Advanced Usage

<a name="a4-1"/>
### Defining defaults

> Use with caution. Defaults are global and will apply to all players. They also could be overriden mistakenly.

*The defaults can be defined before the API is loaded.*

##### PJS.defaultConfig
You can define a [PJS.defaultConfig][defaultConfig] object. This will be applied to all players.
```javascript
var PJS = PJS || {};
PJS.defaultConfig = {width:640,height:320};
```

##### PJS.defaultEvents
Likewise, and events object may be defined. See more here [PJS.defaultEvents][defaultEvents] and a full example [here][example2].
```javascript
var PJS = PJS || {};
PJS.defaultEvents = {onMediaStart:function(event){}};
```

[docs]: http://mtvn-player.github.com/embed-api/docs/
[config]: http://mtvn-player.github.com/embed-api/docs/#!/api/PJS.Player-cfg-config
[events]: http://mtvn-player.github.com/embed-api/docs/#!/api/PJS.Events
[defaultEvents]: http://mtvn-player.github.com/embed-api/docs/#!/api/PJS-property-defaultEvents
[createPlayers]: http://mtvn-player.github.com/embed-api/docs/#!/api/PJS-method-createPlayers
[defaultConfig]: http://mtvn-player.github.com/embed-api/docs/#!/api/PJS-property-defaultConfig
[constructor]: http://mtvn-player.github.com/embed-api/docs/#!/api/PJS.Player
[example1]: /mtvn-player/embed-api/blob/master/test/public/examples/with-constructor.html
[example2]: /mtvn-player/embed-api/blob/master/test/public/examples/default-events.html