Modernizr - a JavaScript library allowing you to use CSS3 & HTML5 while maintaining control over unsupported browsers 

## [Filing a bug?](https://github.com/Modernizr/Modernizr/wiki/Filing-a-bug)
* Read this page before filing a new issue

## [[HTML5 Cross browser Polyfills]]
* links to shims and polyfills that add functionity of new features to older browser. they work well in combo with modernizr's detects.

## [[Undetectables]]
* things that maybe cannot be feature detected.

## [Community Detects](https://github.com/Modernizr/Modernizr/tree/master/feature-detects) 
* Feature detections beyond Modernizr Core. Basically best practice detects for *everything* worth detecting. Some tests may be listed below that are not part of the detects folder yet.

## [[How We Test]]

<hr>

## Server-side implementations
* [[modernizr-server|http://github.com/jamesgpearce/modernizr-server]] (php)
* [[gwtmodernizr|http://code.google.com/p/gwtmodernizr/]]
* [[rack modernizr|https://github.com/marshally/rack-modernizr]] (ruby)
* [[django modernizr|https://github.com/dgouldin/django-modernizr]]
* [[modernizr-rails|https://github.com/russfrisch/modernizr-rails]] (rails 3.1+)
* [[detector|https://github.com/dmolsen/Detector]] (php)
* [[Modernizr for Grails|http://grails.org/plugin/modernizr]] / [[(github sources)|https://github.com/delight/grails-modernizr]]  (Grails 1.3++)
* [Modernizr for Rails Asset Pipeline](https://github.com/tsechingho/modernizr-rails)

## Additional Tests
##### Not in Modernizr [community detects](https://github.com/Modernizr/Modernizr/tree/master/feature-detects) yet (contribute them!)

* [[font smoothing |http://www.useragentman.com/blog/2009/11/29/how-to-detect-font-smoothing-using-javascript/]], [[font-smoothing css prop |http://github.com/Modernizr/Modernizr/pull/114]]
* mp3 play detection via data uri [[http://gist.github.com/253174]]
* boxshadow inset and spread: [[http://pastie.org/967149]]
* :target selector support (and all other selectors) [[http://gist.github.com/441842]]
* [[matchMedia|https://gist.github.com/1192923]] & [[MediaQueryListener|https://gist.github.com/1192960]]
* min-device-pixel-ratio media query [[http://pastie.org/1034786]] (easy to rewrite with `Modernizr.mq`)
* [[iOS5 scrolling|https://gist.github.com/1292309]] Indirect test for one-finger scrolling on iOS 5
* [[text-stroke css prop|http://github.com/Modernizr/Modernizr/issues#issue/116]]
* [[iOS webapp mode|http://github.com/Modernizr/Modernizr/issues/#issue/88]]
* [[attr modified mutation event |http://github.com/Modernizr/Modernizr/issues/#issue/45/]]
* [[volume control|https://gist.github.com/1044377]] (iOS devices volume can't be controlled)

### Other projects with feature detects: 
* [[http://github.com/phiggins42/has.js]] covers common browser bugs and base features
* [[https://github.com/Raynos/feature]] covers Host object detection
* [[mark pilgrim's diveintohtml5 peeks pokes and pointers |http://diveintohtml5.info/peeks-pokes-and-pointers.html]] 
* [[http://diveintohtml5.info/everything.html]] XHR 2.0 stuff in there now too.
* [netzgesta supports](http://www.netzgesta.de/dev/supports/)
* [html5test](https://github.com/NielsLeenheer/html5test)
* [ringmark](http://rng.io/)

### Device detection projects: 
* [[https://github.com/bjankord/Categorizr]] modern device detection script that categorizes devices into 4 categories; desktop, tv, tablet, or mobile

#### Sites that use Modernizr

* [[http://twitter.com/]], Github, NFL, posterous, finishline, american eagle..  etc - [[http://trends.builtwith.com/topsites/Modernizr]]


### Modernizr is used by projects like

* [[Polymaps|http://polymaps.org/]]
* [[HTML5Widgets|http://www.useragentman.com/blog/2010/07/27/cross-browser-html5-forms-using-modernizr-webforms2-and-html5widgets/]]