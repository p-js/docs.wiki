
0.12.0 / 2014-12-02 
==================

 * Remove test code that caused fatal bug in 0.11.0 (0.11.0 is removed from history)
 * Ignore initialize event when video element src equals location.href, which is what FreeWheel sets it to after an ad.
 * Fix issue with playhead and duration display when transitioning from an ad to content, fixes BRBPL-4399. 
 * Prime reporting if swf 404s or times out , BRBPL-4333
 * Reporting tweaks, BRBPL-4380
 * Documentation updates, BRBPL-4375 

0.10.0 / 2014-11-05 
==================

 * Multiple overlays, overlay timing, fixes BRBPL-4342, fixes BRBPL-4342
 * Add crossdomain attr to video el, multiple overlays, fix manager list
 * Update project settings to use .jshintrc and .jsbeautify instead of grunt/settings/ 
 * Add tests for ShareUtil, adjust karma test dev approach
 * Remove dependencies that are now run in pjs/services
 * Update Handlebars to 2.0
 * Remove deps that are not required by VTT availabilty (e.g. cc-prefs-manager)
 * Add WebVTT support from mediaGen BRBPL-4285
 * Support for mediaGen overlays BRBPL-4314
 * Move exports from finish.js into project specific exports
 * Add first test for a manager (ServicesUrlManager)
 * Tests for api callbacks
 * Clean up config initializing and add tests
 * Updates for documentation
 * Change namespace from MTVNPlayer to PJS (MTVNPlayer remains an alias)
 * Use Zepto without "data" module

0.9.4 / 2014-12-31 
==================

 > **support branch**, not included until 0.13.0

 * Use $.noConflict(true) instead of $.noConflict() to return global jQuery to original value.

0.9.3 / 2014-12-5 
==================

 > **support branch**, not included again until 0.9.4 and 0.13.0

 * Catch Coda error so other events will work

0.9.2 / 2014-10-06 
==================

 * Conviva manager
 * Add initializing event 
 * Add constants for user model
 * Remove old endslate code
 * Process share links
 * Underscore 1.7.0 compatibility
 * Use Zepto 1.1.4.
 * Extend PlaylistManager correctly
 * Send blank metadata event on ad complete for FreeWheel
 * Freeze config object, PlayState and Events. 
 * Using the config object more safely
 * Remove config param constants and use functions to access properties
 * Handle video events correctly for FreeWheel
 * Show loading icon while freewheel loads
 * Organize BTG managers
 * Handle config errors better
 * Use placeholder service
 * Work on FreeWheel integration and full episode playback
 * Full episode seeking
 * Template processer takes currentMetadata as argument
 * Use pjs-services to get config and feed and mrss
 * Integrate bento-model-adaptor into ReportingManager, load BTG code
 * Rely on pjs-production.elasticbeanstalk.com for data, mrss is default instead of vmap
 * Remove vmap test, remove mtvn-util for player.js, use pjs-fullscreen and pjs-playlist
 * Remove extra pkg from Gruntfile, add dirs to clean task
 * Add karma unit tests and coveralls.io coverage

0.8.0 / 2014-09-09 
==================

 * BRBPL-4258: Always dispatch performance events, pages decided if they want to use them. Add performanceStartTime to flashvars so Prime can use the same start time for internal reporting.
 * Run jsbeautifier:verify when running grunt:release.
 * Use new logger, fixes BRBPL-4235
 * Minor refactoring.
 * Added metadata event to playlist manager to fire when mrss is parsed and ready. reporting-manager now listens for this metadata event to pass the metadata to bento.

0.7.2 / 2014-08-08 
==================

 * Fix html5 fullscreen. Fixes BRBPL-4220.

0.7.1 / 2014-07-28 
==================

 * Fix for CC prefs and legacy html5 player on orientation change. Fixes BRBPL-4037.
 * Fix for source maps when using /pjs?v= urls

0.7.0 / 2014-07-24 
==================

 * Pass tve attributes in for flash and for html5 players. Fixes BRBPL-4088. 
 * Instead of replacing with rigger, replace with grunt-replace, then rig. Removes dependency on giannif/grunt-rigger.
 * Rename vmap.js to player.js.
 * Better error handling for feeds.
 * Fix issue with config.ready true, fix issue with configloader and in page config values.
 * Use mediagen-parser 0.3.1 and fix include for pjs-video.
 * Don't run NativeControlsManager if config param isFlash is true. 
 * Remove plato from grunt release task. Should be run separately.
 * Added params to force json/hls mediagens from feeds
 * Handle ajax errors for feeds. 
 * Remove examples and example-templates and move them to their own project.
 * Process media gen and feed template vars.
 * Added MediaGen Parser project
 * Use video 1.6.0, replace stop with pause. There's no stop method on the html5 video element.
 * updated mrss-parser dependency version
 * Resume work on mrss support.
 * Remove Modules.Events. 

0.6.3 / 2014-06-11 
==================

 * Fix for performance event for flash player.

0.6.2 / 2014-05-27 
==================

 * Fix issue with parsing metadata for html5 legacy player.

0.6.1 / 2014-05-27 
==================

 * Use production urls for dependencies. 
 * Fix dialog manager showing multiple panels if invoked repeatedly. 
 * Remove html and cc-panel-view now that they're in pjs-cc-panel.

0.6.0 / 2014-05-27 
==================

 * CC panel support for legacy HTML5 Player.
 * Inline pjs-dialog and pjs-cc-panel.

0.5.4 / 2014-05-16 
==================

 * Using correct path for reporting module.

0.5.3 / 2014-05-16 
==================

 * Adjust CSS for Captions Panel.
 * Pass api callbacks a ref to the api.
 * Fix issue with muting.
 * Build source maps.
 * Added QoSManager to managers list
 * Proxy INDEX_CHANGE event from Playist to player API.
 * TopPanel (metadata panel) default is off.
 * Fire mediaEnd event on index change. Clear captions on media end.
 * Fix loading icon for flash polyfill state discrepancies.
 * Invoke goLive instead of play if isLive and not isDVR, and play has never been called.
 * Simple CC Manager displays text over the video from a Video.Events.TIMED_TEXT event. 
 * No longer invoking preventDefault in PlayerView event handlers, since they brok CC Pref Panel.
 * If isLive and not isDVR invoke goLive method when play is clicked.
 * Update GUI to use isLive and isDVR separately.
 * Wmode opaque required for controls to render over flash in IE.
 * Handle both touch and mouse events for PlayerView. 
 * Handle both click and mouse events for BigButtonPlayView.
 * Add index property to playlist items.
 * Add playlist back to vmap, uplynk. Add the ability to specify the playlist in the config.
 * Fixed Reporting callback names
 * Fix for auto creation of players.
 * Reporting integration.

0.5.2 / 2014-04-30 
==================

 * Apply CSS reset to mtvn-p class.


0.5.0 / 2014-04-28 
==================

 * PJS will use video element in placeholder if it exists (useful for chromecast). 
 * Support playURI for pjs. 
 * Remove complicated playlist stuff from pjs for now. 
 * Remove bento stuff for now.
 * Use config-loader package to load configs and mediaGens, and process them.
 * Don't send `METADATA` events on duration change, use `DURATION_CHANGE` event. `player.currentMetadata.duration` will be up to date if checked. 
 * Ability to set live controls from config using isLive property.
 * If there is no vmap URL and there is a testSrc, use it.
 * Set video module dontManagePlayhead to false.
 * Live stream rewind button.
 * Add goLive and isLive methods to the api tier.
 * Use jQuery for flash build, Zepto for html5, vmap.

0.4.1 / 2014-03-20 
==================

 * Fix timestamp and version for minified builds.

0.4.0 / 2014-03-20 
==================

 * Manage UI state for mouse events. 
 * Fix UserManager. Integrate volume events.
 * Include extracted vmap-parser.
 * Process ranges in model instead of vmap-parser. 
 * Refactor out concat task. Include exports instead of contacting.
 * Use swfobject installed with bower. 
 * Fix ref to Modules.ALL in showPlaceholder method.
 * Update config url template.
 * Ignore form factor errors, for now.
 * Wrap localStorage reference in a try/catch
 * Added a console shim for IE, to be used at least temporarily. Some jshint tweaks.
 * Zepto is built independently, since they don't support bower. See https://github.com/madrobby/zepto/issues/789#issuecomment-21367025
 * Upgrade Zepto to 1.1.2
 * TopPanel work. Pull share items from config.
 * Support for top panel metadata/share.
 * CC prefs are peristent. UserManager extends Backbone.Model.
 * Captionator integration and CC Pref integration.
 * Support segmented scrubber. 
 * Move url util into url-util.
 * Update QUnit. Fix placeholders test.
 * Moved module-manager into p-js project, since it's not used by legacy flash/html5.

0.3.7 / 2013-12-18 
==================

 * Set a flag to know whether or not the panel is shown.

0.3.6 / 2013-12-18 
==================

 * Fix build path error.

0.3.5 / 2013-12-17 
==================

 * Use new package-manager (0.8.1) with css loading bug fix.

0.3.4 / 2013-12-10 
==================

 * Use cc-prefs 0.3.6

0.3.3 / 2013-12-05 
==================

 * Fix build error. Resolving underscore to 1.5.2.

0.3.2 / 2013-12-05 
==================

 * 0.3.2
 * Use cc pref package 0.3.5
 * Fix for cc pref panel flicker before load.  - using package-mananager 0.8.0  - appending panel to dom after delay

0.3.1 / 2013-12-03 
==================

 * Updating default cc-prefs module to 0.3.4

0.3.0 / 2013-12-03 
==================

 * Fix instantiation errors with legacy argument.
 * Support for the legacy html5 player and the closed caption preference panel.
 * Support for getting the volume from Prime. Requires more work for getting the current volume for HTML5.

0.2.1 / 2013-10-14 
==================

 * Fix error messaging for video content

0.2.0 / 2013-10-14 
==================

 * Tweaks to Corrective Seeking. Only Corrective Seek when the user enters an ad. 
 * Closed Captioning. 
 * Refactor Gruntfile.js so it does the deploying with grunt-push-svn. This eliminates the need for a build dir and many other complexities.
 * Hide big play/pause with native controls and chromeless form factor. 
 * Fix performance measurement.
 * BRBSUPPORT-1616 flash handles the fullscreen event
 * Setting video element to position absolute.
 * Start ui timer on media start. 
 * Fix weird issue with dialog and append vs appendTo.
 * Refactored error messaging.
 * Moved example templates to their own dir.

0.1.0 / 2013-09-12 
==================

  * Moved README.md to the github wiki.
  * Removed dependency on jsonp, using CORS headers.
  * Using only _mtvnPlayerReady instead of two Arrays. 
  * Deprecating `MTVNPlayer.createPlayers`, instead just pass selector to `MTVNPlayer.Player`. 
  * Fire vmap "resume" callback only after pause.
  * Generate examples for each type of player. Copy examples and tests to deployment dir and rewrite paths so they'll work.
  * Moved jquery plugin to separate file for vmap, to simplify.

0.0.0 / 2013-08-29 
==================

  * auto play support (lots of placeholder refactoring).
  * only show verbose message if local storage is set. `localStorage.setItem("mtvnVerboseErrorMessaging", true);`. 
  * Handling errors from the video module and showing a message. 
  * Fix for age gate message. 
  * not setting the video src when the item is ready, not sure why that was there.
  * updates to the dialog component.
  * AgeGate
  * refactor vmap url generation. rename constant.
  * performance measurement changes.
  * play URI fix for HTML5 Player. override push on _mtvnPlayerAPIReady.


# Reset to 0.0.0


3.5.0 / 2013-08-22 
==================

  * using constants for config props (since I had a typo, and that shouldn't happen).
  * removed mrss tests since they're not set up yet.
  * removing testem.json since tests are run with grunt-testem.
  * fix unit tests. 
  * fix placeholder show at the end of content by adding an option for the destroy method to leave the element intact. 
  * by default, don't hide controls during ads (fullscreen is gone, and we have corrective seeking working).
  * unit tests for ad time ranges
  * corrective seeking - seeking past a point where an ad hasn't been watched, will return you to the point of the ad you haven't watched. throw error on undefined event names.

3.4.0 / 2013-08-14 
==================

  * segmented scrubber support
  * getting rid of $playerTarget where it's not needed.
  * big play button
  * using underscore 1.5.1. 
  * localStorage progressively enhanced.
  * support for mrss playlist and flash playback.

3.3.0 / 2013-07-30 
==================

  * refactored PlaybackManager. removed VMAPPlaybackManager. refactored out shared video element into its own manager. volume is now stored in local storage. added isSeeking and isPaused to top tier. injecting CSS at bootup. more tweaks to the loading icon manager.
  * fullscreen fixes
  * Fullscreen refactoring. Full Ep refactoring.
  * fix native controls
  * using GUI 0.3.0
  * adjust loading icon css.
  * more loading icon tweaks.
  * loading icon responding to stalled state. buffering state has been removed since it's not quite useful, stalled is a better indication of when we need to show the loading icon.
  * loading icon, shown only before first play event for now.
  * optimized big play button. - not loading it at runtime, but it's compiled in.(Adds 2k to initial download) - no hover image, instead just increase opacitiy a little.
  * added PlayerView to listen to touch/mouse events on the video element. api sends buffered event and duration event separated gui code into AdDisplay, Controls and Native Control Managers.
  * calculate offset if not provided in vmap.

3.2.0 / 2013-07-11 
==================

  * message startIndex into player if it's specified in config (html5 player)
  * unicorn references renamed to vmap.
  * Best practice for underscore, don't _.bindAll(this) without method names.
  * Math.ceil time so we don't see your ad will resume in 0.
  * handle a seek time of undefined better.
  * don't hide the native controls while the user is scrubbing, it causes the player to break.
  * don't check for width/height isNaN, Zepto/jQuery will do that for you.
  * Auto-creating players for where data-auto-create exists. Updating GUI path.
  * set width and height of placeholder so css isn't required.
  * stringifying css instead of doing it manually
  * vmapURL is a jsonp url, so don't go through the proxy.
  * cleaned up element structure.
  * Learn more button is now passed the ClickThrough url from the vmap.
  * Ad GUI and Ad Model updates. Default packages. Update default form factors.

3.1.0 / 2013-06-26 
==================

  * updating dialog dependency path
  * start 3.1.0


2.7.0 / 2013-03-11 
==================

  * 2.7.0 is mostly internal refactoring. 
  * BRBSUPPORT-1343 removing instance from hash map correctly when invoking destroy.
  * Create HTML5 Player when on Wii U. Closes #18 BRBPL-3517

2.6.4 / 2013-03-05 
==================

  * BRBSUPPORT-1343 Fixes #10. Destroy method - Destroy must be invoked when removing a player on ie8 and lower, to avoid throwing an error (Null is not an object). This has to do solely with the way flash and ie8 interact, and is not an embed-api issue per se. Calling destroy will also remove the player instance from a global hash.


2.6.3 / 2013-02-19 
==================

  * Structural change. Setting the width and height on the container element, and always setting player height and width to 100%. This is so other components can go inside the container element and use the height and width. 
  * Fix for isHTML5Player and jQuery plugin, remove the placeholder. 
  * Using underscore's isArray method instead of checking instanceof.

2.6.2 / 2013-02-12 
==================

  * Refactoring for endslate. 

2.6.1 / 2013-02-11 
==================

  * Discarded Zepto on non-IE browsers for consistency. Could be added back as an optimization.
  

2.6.0 / 2013-02-10 
==================

  * [BRBPL-3223](http://jira.mtvi.com/browse/BRBPL-3223) Support for loading endslate module.
  * [BRBPL-3461](http://jira.mtvi.com/browse/BRBPL-3461) jQuery Plugin only used for flash players. 
  * Package management with `MTVNPlayer.provide` and `MTVNPlayer.require`

 
2.5.1 / 2013-1-14 
==================

  * [BRBPL-3426](http://jira.mtvi.com/browse/BRBPL-3426) handle performance event from the flash and html5 player. handle config event from html5 player. 


2.5.0 / 2013-1-3 
==================

  * [BRBPL-3345](http://jira.mtvi.com/browse/BRBPL-3345) Support for placeholders and jQuery style event binding and method invokation.
  * `on`, `off`, and `one` deprecate `bind`, `unbind`, and `once`, respectively. 
  * Event name change - 'on' is no longer needed to prefix events. e.g. `player.on("ready",..` instead of `player.on("onReady",..`.
  * Support for filtered events such as `playStateChange:playing`. 
  * Support for cue points `playheadUpdate:20`, fires at 20 seconds.
  * Fixed a bug where events fired in the reverse order they were added. They now fire in order.
  * `MTVNPlayer.getPlayer(uri)`, gets a player that was created with a specific uri.
  * `MTVNPlayer.gc()`, remove any players that aren't in the document from the MTVNPlayer's internal hash map.
  * Fixed issue with `MTVNPlayer.defaultConfig` overriding configs passed to players.
  * Now using `MTVNPlayer.defaultConfig` when invoking new `MTVNPlayer.Player`. It was only used with `MTVNPlayer.createPlayers()` previously.
  * Converted buster unit tests to QUnit tests. Increased coverage.


2.4.4 / 2012-12-14 
==================

  * [BRBPL-3353](http://jira.mtvi.com/browse/BRBPL-3353) Load HTML5 for Android 4 and up.


2.4.3 / 2012-11-29 
==================

  * [BRBPL-3350](http://jira.mtvi.com/browse/BRBPL-3350) Fix Prime 2 play state inconsistencies. 


2.4.2 / 2012-11-10 
==================

  * [BRBPL-3232](http://jira.mtvi.com/browse/BRBPL-3232) Kindle Fire support. 
  
  
2.4.1 / 2012-11-10 (broken, bug fix in 2.4.2)
==================

  * Fix for [once](http://mtvn-player.github.com/embed-api/docs/#!/api/MTVNPlayer.Player-method-once) method: unbind the event before calling the callback, in case the callback triggers the event again.
 

2.4.0 / 2012-8-30 
==================
  * New event: [onFullScreenChange](http://mtvn-player.github.com/embed-api/docs/#!/api/MTVNPlayer.Events-event-onFullScreenChange).
  * Fix for Prime 2 and [currentMetadata.index](http://mtvn-player.github.com/embed-api/docs/#!/api/MTVNPlayer.Player-property-currentMetadata).
  * [BRBPL-2890](http://jira.mtvi.com/browse/BRBPL-2890) Show user clip share from API. 
  * Share reporting for endslate or other future gui elements.
  * syndicated.js - the syndicated.js build goes in an iframe and wraps exactly one player that's in that iframe.


2.3.1 / 2012-7-18
==================
  * 2.3.0 had a build error.
 

2.3.0 / 2012-7-18
==================
  * bug fix for BRBPL-2356, was passing id instead of contentWindow.
  * fix issue with sid introduced in module refactoring.
  * write the version to MTVNPlayer.version.
  * fix [setVolume](http://mtvn-player.github.com/embed-api/docs/#!/api/MTVNPlayer.Player-method-setVolume), was invoking wrong flash method.
  * including swfobject in the build.
  * New event: [onIndexChange](http://mtvn-player.github.com/embed-api/docs/#!/api/MTVNPlayer.Events-event-onIndexChange).
  * Self-invoking Constructor - In case `MTVNPlayer.Player` is called without the `new` keyword.
  * New property: [isHTML5Player](http://mtvn-player.github.com/embed-api/docs/#!/api/MTVNPlayer-property-isHTML5Player).
  * Fixed cascading configuration issue with width and height being set to empty strin when parsed from the style attribute.
  * [BRBPL-2572](http://jira.mtvi.com/browse/BRBPL-2572) Allow events to be queued before player is ready.
  * Maintaining correct aspect ratio and dimensions for embed API method [getEmbedCode](http://mtvn-player.github.com/embed-api/docs/#!/api/MTVNPlayer.Player-method-getEmbedCode).