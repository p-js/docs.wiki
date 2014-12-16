You can push callbacks into the `_pjsPlayerReady` array and they will fire for every new player that's created. This gives you nice decoupling. 

```javascript
var _pjsPlayerReady = _pjsPlayerReady || [];
_pjsPlayerReady.push(function(player){
    // I didn't create this player, but I can still tie into events.
    player.on("stateChange",function(event){});
    });
});
```

`_pjsPlayerReady` is a global variable, be sure not to override it.