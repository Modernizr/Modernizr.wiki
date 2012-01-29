Modernizr - a JavaScript library allowing you to use CSS3 & HTML5 while maintaining control over unsupported browsers 

# Filing a bug?
[Please read this page](https://github.com/Modernizr/Modernizr/wiki/Filing-a-bug) before filing an issue!

# Modernizr Ecosystem
### [[HTML5 Cross browser Polyfills]]
* links to shims and polyfills that add functionity of new features to older browser. they work well in combo with modernizr's detects.

### [[Undetectables]]
* things that maybe cannot be feature detected.

### [Community Detects](https://github.com/Modernizr/Modernizr/tree/master/feature-detects) 
* Feature detections beyond Modernizr Core. Basically best practice detects for *everything* worth detecting. Some tests may be listed below that are not part of the detects folder yet.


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
* [[font smoothing |http://www.useragentman.com/blog/2009/11/29/how-to-detect-font-smoothing-using-javascript/]], [[font-smoothing css prop |http://github.com/Modernizr/Modernizr/pull/114]]
* mp3 play detection via data uri [[http://gist.github.com/253174]]
* boxshadow inset and spread: [[http://pastie.org/967149]]
* :target selector support (and all other selectors) [[http://gist.github.com/441842]]
* min-device-pixel-ratio media query [[http://pastie.org/1034786]]
* [[elem.dataset test (from phiggins/dojo)|http://pastie.org/1098083]]
* [[position:fixed|http://gist.github.com/581815]]
* [[media queries|http://github.com/Modernizr/Modernizr/issues#issue/49]]
* [[MediaQueryListener|https://gist.github.com/1192960]]
* [[matchmedia|https://gist.github.com/1192923]]
* [[iOS5 scrolling|https://gist.github.com/1292309]] Indirect test for one-finger scrolling on iOS 5
* [[text-stroke css prop|http://github.com/Modernizr/Modernizr/issues#issue/116]]
* [[iOS webapp mode|http://github.com/Modernizr/Modernizr/issues/#issue/88]]
* [[attr modified mutation event |http://github.com/Modernizr/Modernizr/issues/#issue/45/]]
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
* [[http://github.com/phiggins42/has.js]] covers common browser bugs and base features
* [[https://github.com/Raynos/feature]] covers Host object detection
* [[mark pilgrim's diveintohtml5 peeks pokes and pointers |http://diveintohtml5.org/peeks-pokes-and-pointers.html]] 
* [[http://diveintohtml5.org/everything.html]] XHR 2.0 stuff in there now too.


#### Sites that use Modernizr

* [[http://twitter.com/]], Github, NFL, posterous, finishline, american eagle..  etc - [[http://trends.builtwith.com/javascript/Modernizr]]


### Modernizr is used by projects like

* [[Polymaps|http://polymaps.org/]]
* [[HTML5Widgets|http://www.useragentman.com/blog/2010/07/27/cross-browser-html5-forms-using-modernizr-webforms2-and-html5widgets/]]