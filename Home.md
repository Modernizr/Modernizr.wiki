Modernizr - a JavaScript library allowing you to use CSS3 & HTML5 while maintaining control over unsupported browsers 
(thx @songvang)


[[Shims and fallbacks]]

Modernizr is used by
* http://polymaps.org/
* http://www.useragentman.com/blog/2010/07/27/cross-browser-html5-forms-using-modernizr-webforms2-and-html5widgets/

test page from lucideer: 
"http://stuff.lucideer.com/Modernizr":http://stuff.lucideer.com/Modernizr 

*good for tests outside of modernizr core:*
* webgl
* ie8 compat mode "http://github.com/Modernizr/Modernizr/issues#issue/46":http://github.com/Modernizr/Modernizr/issues#issue/46 
* font smoothing
* enhancejs stuff
* mp3 play detection via data uri "http://gist.github.com/253174":http://gist.github.com/253174  

pre. Modernizr.addTest('orientation',function(){ 
    return 'ondeviceorientation' in window;
})


pre. Modernizr.addTest('textshadow',function(){ 
    return document.createElement('div').style.textShadow === '';
})


pre. Modernizr.addTest('ie8compat',function(){
    return !window.addEventListener && document.documentMode && document.documentMode == 7;
});

tests for boxshadow inset and spread: "http://pastie.org/967149":http://pastie.org/967149 


pre. var hasStrictMode = (function(){ "use strict"; return !this; })(); // via kangax


"http://gist.github.com/441842":http://gist.github.com/441842  :target selector support (and all other selectors)


"http://pastie.org/1034786":http://pastie.org/1034786   min-device-pixel-ratio media query

fullscreen video support.. 
webkitDisplayingFullscreen: false
webkitSupportsFullscreen: true
mozilla appears to have nothing like this exposed.

Function.caller

pre. supportsCaller = (function(undefined) { function test() { return test.caller !== undefined } return test() })()`

"http://pastie.org/1068045":http://pastie.org/1068045  modernizr lite. prefix testing  -- similar lite version done here "http://github.com/Modernizr/Modernizr/issues#issue/89":http://github.com/Modernizr/Modernizr/issues#issue/89
"file api test":http://github.com/IPGlider/Modernizr/commit/86e757bc3a42b787f79889ed4cf36f5eb4718b85
"elem.dataset test":http://pastie.org/1098083 from phiggins/dojo


html5forms
 - http://dl.dropbox.com/u/598365/html5forms/html5forms.html by diego
 - html5widgets by zoltan

lots of other small modernizr tests already in the issue tracker.
and tests at: http://diveintohtml5.org/peeks-pokes-and-pointers.html and mark's main detection page.