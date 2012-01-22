Modernizr - a JavaScript library allowing you to use CSS3 & HTML5 while maintaining control over unsupported browsers 

# Filing a bug?
[Please read this page](https://github.com/Modernizr/Modernizr/wiki/Filing-a-bug) before filing an issue!

# Other pages 
### [[HTML5 Cross browser Polyfills]]
^ that has a lot of super useful links. Check it for sure.
### [[Undetectables]]
^ things that maybe cannot be feature detected.

## modernizr lite
[[modernizr lite gist |http://gist.github.com/598008]] just the basics.


## Server-side implementations
* [[modernizr-server|http://github.com/jamesgpearce/modernizr-server]] (php)
* [[gwtmodernizr|http://code.google.com/p/gwtmodernizr/]]
* [[rack modernizr|https://github.com/marshally/rack-modernizr]] (ruby)
* [[django modernizr|https://github.com/dgouldin/django-modernizr]]
* [[modernizr-rails|https://github.com/russfrisch/modernizr-rails]] (rails 3.1+)
* [[detector|https://github.com/dmolsen/Detector]] (php)
* [[Modernizr for Grails|http://grails.org/plugin/modernizr]] / [[(github sources)|https://github.com/delight/grails-modernizr]]  (Grails 1.3++)

## Additional Tests, not in Modernizr core:
* ie8 compat mode [[http://github.com/Modernizr/Modernizr/issues#issue/46]]
* [[font smoothing |http://www.useragentman.com/blog/2009/11/29/how-to-detect-font-smoothing-using-javascript/]]
* mp3 play detection via data uri [[http://gist.github.com/253174]]
* boxshadow inset and spread: [[http://pastie.org/967149]]
* :target selector support (and all other selectors) [[http://gist.github.com/441842]]
* min-device-pixel-ratio media query [[http://pastie.org/1034786]]
* [[file api test|http://github.com/IPGlider/Modernizr/commit/86e757bc3a42b787f79889ed4cf36f5eb4718b85]]
* [[elem.dataset test (from phiggins/dojo)|http://pastie.org/1098083]]
* [[position:fixed|http://gist.github.com/581815]]
* [[background-clip: text|http://github.com/Modernizr/Modernizr/issues#issue/89/comment/289104]]
* [[table display|http://pastebin.com/Gk9PeVaQ]]
* [[data uri's|http://github.com/Modernizr/Modernizr/issues#issue/14]]
* [[APNG|http://github.com/Modernizr/Modernizr/issues#issue/32/comment/273035]]
* [[media queries|http://github.com/Modernizr/Modernizr/issues#issue/49]]
* [[MediaQueryListener|https://gist.github.com/1192960]]
* [[matchmedia|https://gist.github.com/1192923]]
* [[iOS5 scrolling|https://gist.github.com/1292309]] Indirect test for one-finger scrolling on iOS 5
* [[web audio api & audio data api|https://gist.github.com/877904]]
* [[`details` element|http://github.com/Modernizr/Modernizr/issues#issue/75]]
* [[`pointer-events:none` |http://github.com/Modernizr/Modernizr/issues#issue/80]]
* [[font-smoothing css prop |http://github.com/Modernizr/Modernizr/pull/114]]
* [[text-stroke css prop|http://github.com/Modernizr/Modernizr/issues#issue/116]]
* [[iOS webapp mode|http://github.com/Modernizr/Modernizr/issues/#issue/88]]
* [[desktop notifications|http://github.com/Modernizr/Modernizr/issues/#issue/128]]
* [[background-size:cover|http://github.com/Modernizr/Modernizr/issues/#issue/137]]
* [[attr modified mutation event |http://github.com/Modernizr/Modernizr/issues/#issue/45/]]
* [[stylable scrollbars|https://gist.github.com/948808]]
* [[volume control|https://gist.github.com/1044377]] (iOS devices volume can't be controlled)
* [[unicode characters|https://gist.github.com/1437455]]

#### some inline plugin tests

    Modernizr.addTest('orientation',function(){ 
        return 'ondeviceorientation' in window;
    })


    Modernizr.addTest('speechinput', function(){
        var elem = document.createElement('input'); 
        return 'speech' in elem || 'onwebkitspeechchange' in elem; 

        //  - 'webkitSpeech' in elem -> does`t work correctly in all versions of Chromium based  
        //  browsers: can return false even if they have support for speech (http://i.imgur.com/2Y40n.png)
        //  - testing with 'onwebkitspeechchange' seems to fix this problem
    });


    Modernizr.addTest('textshadow',function(){ 
        return document.createElement('div').style.textShadow === '';
    })


    Modernizr.addTest('ie8compat',function(){
        return !window.addEventListener && document.documentMode && document.documentMode == 7;
    });

 
    Modernizr.addTest('timedtrack',function(){ // subtitle support for html5 video, thx @ourmaninjapan
        return !!document.createElement('track').track;
    });
   
    // media queries test must be added into the source... (for now)
    tests['mediaqueries'] = function(){ return testMediaQuery('only all'); }

    var hasStrictMode = (function(){ "use strict"; return !this; })(); // via kangax


    // Function.caller
    supportsCaller = (function(undefined) { function test() { return test.caller !== undefined } return test() })()`

    // server sent events aka eventsource
    Modernizr.addTest('eventsource', function(){ return !!window.EventSource; });


### more feature tests..
* lots of other small modernizr tests already in [[the issue tracker |http://github.com/Modernizr/Modernizr/issues]].
* [[mark pilgrim's diveintohtml5 peeks pokes and pointers |http://diveintohtml5.org/peeks-pokes-and-pointers.html]] 
* [[http://diveintohtml5.org/everything.html]] XHR 2.0 stuff in there now too.
* [[http://github.com/phiggins42/has.js]]


#### Sites that use it:

* [[http://twitter.com/]], NFL, posterous, finishline, american eagle..  etc - [[http://trends.builtwith.com/javascript/Modernizr]]


### Modernizr is used by projects like

* [[Polymaps|http://polymaps.org/]]
* [[HTML5Widgets|http://www.useragentman.com/blog/2010/07/27/cross-browser-html5-forms-using-modernizr-webforms2-and-html5widgets/]]