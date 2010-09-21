So here we're collecting all the shims, fallbacks, and polyfills in order to supplant html5 functionality in browsers that don't natively support them.

The general idea is that: we, as developers, should be able to develop with the HTML5 apis, and scripts can create the methods and objects that should exist. Developing in this future-proof way means as users upgrade, your code doesn't have to change but users will move to the better, native experience cleanly.

## ... and here we go!

### svg 
* svgweb: [[http://code.google.com/p/svgweb/]]
* raphael: [[http://raphaeljs.com/]]

### svg smil
* fakesmil: [[http://leunen.d.free.fr/fakesmile/]]

### canvas
* excanvas [[http://code.google.com/p/explorercanvas/]]
* silverlight bridge [[http://blogs.msdn.com/b/delay/archive/2009/08/24/using-one-platform-to-build-another-html-5-s-canvas-tag-implemented-using-silverlight.aspx]] [[demo page|http://paulirish.com/work/canvasShims/]]
* canvas-text [[http://code.google.com/p/canvas-text/]] *only neccessary for canvastext in IE, really*

### device element
* [[http://http://dev.w3.org/html5/html-device/]]

### EventSource
* jQuery.EventSource [[http://github.com/rwldrn/jquery.eventsource]]

### web storage
* sessionstorage [[http://code.google.com/p/sessionstorage/]]
* ssw [[http://github.com/molily/javascript-client-side-session-storage]] *doesnt use html5 api*
* storage polyfill [[http://gist.github.com/350433]]
* lawnchair [[http://blog.westcoastlogic.com/lawnchair/]] *doesnt use html5 api*
* jStorage [[http://www.jstorage.info/]] *doesnt use html5 api*
* realStorage [[http://code.google.com/p/realstorage/]] *doesnt use html5 api*

### Ruby
* Ruby inline-table CSS fallback [[http://sideshowbarker.net/2009/11/13/html5-ruby/#comment-3388]]
  * May not work in Chrome

### sectioning elements
* html5shim [[http://code.google.com/p/html5shim]] 
  * remy sharp, jon neal & community. enables for print use, as well.
* innerShiv [[http://jdbartlett.github.com/innershiv/]]
  * joe bartlett, enables elements for innerhtml use

### UndoManager
* None yet! [[Specification|http://dev.w3.org/html5/spec-author-view/dnd.html#the-undomanager-interface]]


### video
* mediaelement.js [[http://mediaelementjs.com/]]
  * custom swf player. consistent UI across browsers and flash
* html5media [[http://github.com/etianen/html5media]] *uses flowplayer swf for fallback*

#### video timed track (subtitles)
* videosub [[http://www.storiesinflight.com/js_videosub/]]

### web sql database
* clientdb.js [[http://bitbucket.org/malde/bespin-malde/src/16664c5e59e4/frontend/js/db/clientdb.js]] *requires gears. non-html5 api*
* webstorageportabilitylayer [[http://code.google.com/p/webstorageportabilitylayer/]] *requires gears. non-html5 api*
* SQLjs [[http://code.google.com/p/sqljs/]] *requires gears. non-html5 api*

### webforms
* WestonRuter's [[http://code.google.com/p/webforms2/]] 
* diego perini's forms [[http://dl.dropbox.com/u/598365/html5forms/html5forms.html]]
* zoltan's html5widgets [[http://www.useragentman.com/blog/2010/07/27/cross-browser-html5-forms-using-modernizr-webforms2-and-html5widgets/]]

### WebGL
* WebGL Specification (work in progress) [[https://cvs.khronos.org/svn/repos/registry/trunk/public/webgl/doc/spec/WebGL-spec.html]]

### webworkers
* fakeworker [[http://code.google.com/p/fakeworker-js/]]
* web worker api shim [[http://html5-shims.googlecode.com/svn/trunk/demo/workers.html]]

### websockets, CORS (Cross Origin Resource Sharing)
* web-socket-js [[http://github.com/gimite/web-socket-js/]]
  * supports CORS fallback
* atmosphere jquery plugin [[http://jfarcand.wordpress.com/2010/06/15/using-atmospheres-jquery-plug-in-to-build-applicationsupporting-both-websocket-and-comet/]]
  * fallback to comet long-polling

### geolocation
* geolocation shim [[http://gist.github.com/366184]]
* geo-location-javascript [[http://code.google.com/p/geo-location-javascript/]]
  * mobile-centric: nonstandard blackberry and webos tricks

### application cache
* html5-gears [[http://code.google.com/p/html5-gears/]]

### hashchange / AJAX session history
* Ben Alman's hashchange jQuery plugin [[http://benalman.com/projects/jquery-hashchange-plugin/]]

### history.pushState, history.replaceState, window.onpopstate
* Fortes's history.js [[http://github.com/fortes/history.js/]] *maybe?*

### Support for `<output>`, `<progress>`, `<meter>`, `<details>` and `<summary>`, `<menu>`, `<command>`, `<datalist>`, `<keygen>` elements..
* none.

### drag n drop
* none!


### Audio data API
* none yet!
  * [[HTML5 Audio Specification|http://dev.w3.org/html5/spec/Overview.html#audio]], [[Mozilla Audio Data API|https://wiki.mozilla.org/Audio_Data_API]] 

### ECMAScript 5
* es5-shim [[http://github.com/kriskowal/es5-shim/blob/master/es5-shim.js]]


### css3 selectors
* selectivizr [[http://selectivizr.com/]]
  * ie6-8 support

### css3 styles
* css3pie [[http://css3pie.com/]]
  * supports: border-radius, box-shadow, multiple backgrounds, basic linear gradients



### everything. :)
* google chrome frame [[http://code.google.com/chrome/chromeframe/]]


## page maintenence

#### General template.. for all (yes, all) html5 features:  

    ### feature name
    * name of script [[link to script]]
      * author, relevant notes, jquery/dojo dependency?
    **associated feature detection**



## many of these were sourced from

* [[http://www.html5patch.org/]]
* [[http://code.google.com/p/html5-shims/wiki/LinksandResources]]
* [[http://www.delicious.com/paul.irish/html5]]



