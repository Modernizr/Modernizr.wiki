# The Undetectables
# These things cannot be feature detected

#### They must rely on either 
1. UA sniffing 
1. Browser inferences
1. Providing the same (slow) fix to everyone

### The list of Undetectables:
* `<select>` display in IE6
* addProtocolHandler() support (exists in webkit but doesnt do anything)
* Some ie6 css bugs like [[duplicate characters bug |http://www.positioniseverything.net/explorer/dup-characters.html]]
* CSS Generated Content support
  * Could be detected by using generated content to alter the width or height of an element ([[Dirty example |http://jsfiddle.net/z7fTg/2/]])
* Memory leaks. in general
* File Drag 'n Drop (webkit doesnt expose a global DataTransfer constuctor to inspect) [[issue 57|https://github.com/Modernizr/Modernizr/issues#issue/57]]
* script tag onload/onerror/onreadystatechange actual behaviour (atomicity, order, etc etc)
* link tag / stylesheet onload actual behaviour (exists in webkit / ff but never fires)
* Feature detect false positives for box-shadow, border-radius, etc (happens in Aurora/Midori/etc) [[issue 169 |https://github.com/Modernizr/Modernizr/issues#issue/169]]
* PNG alpha transparency
* `timeupdate` video/audio event fires inconsistently across webkit and moz
* HTML5 video readyState is inconsistent across webkit(4) and moz(3) 
* FOUT behavior of Gecko's @font-face support
* ClearType disabling during opacity changes
* [[Browserscope Networking Results |http://www.browserscope.org/?category=network&]] (|| script, css, etc)
* canPlayType() results on mobile are unreliable
* pointer-events false positive in Opera
* The look of the various *-resize cursors is very different across browsers and platforms.
* keyboard event bugs, especially related to the keydown/keypress events, and the keyCode/charCode event properties.  
  * Best documented and fixed by the [[Google Closure guys |http://code.google.com/p/closure-library/source/browse/trunk/closure/goog/events/keyhandler.js]]
* whether a scroll wheel event is coming from a continuous device like a trackpad or the Magic Mouse or from a traditional clicking scroll wheel (in webkit).  
  * An event like MozMousePixelScroll would be nice to have standardized, since that gives consistent numbers in both circumstances.
* Case (in)sensitivity of `onhashchange`. IE8 (maybe 9 too?) is case insensitive, all others are case sensitive (HTML5 requires case sensitivity). Can't be detected without actually triggering a hashchange event.
* Whether a CSS transition can use (or did use) [accelerated compositing](https://trac.webkit.org/wiki/QtWebKitGraphics#Acceleratedcompositing). This is important because if an effect isn't going to be hardware-accelerated, then an old-fashioned setTimeout animation is often more performant than a non-accelerated CSS transition. In general, there's no reliable way to measure the framerate of a CSS transition. 
* preload attribute support (video/audio), can't be tested without bandwidth-consuming tests (Chrome has implemented the preload-IDL, but not the feature)
* interactive form validation, (Chrome and Safari do support costraint validation, but not the interactive part (missing UI))
* IE display transparency bug on height > 4096px
* strange CSS bug (I think IE only) where certain types of positioning of an &lt;input type=text> element can cause that element's autocomplete box to not render at the same location as the actual input box.
* whether (and how much) a browser supports &amp;shy; or &lt;wbr> and if it correctly allows long string text to break and if it renders a - properly at the break
* strange treatment of &lt;!-- --> comment nodes in the DOM (in IE)... like in some cases, a comment node will be moved to be a child of the previous element even though it's not a child proper. Can cause things like :empty to fail differently.
* CSS alpha (in IE) with partial transparency overlaid on the top of certain elements, like &lt;select> and flash, will cause the item (or the part overlaid) to be hidden rather than showing through the transparency, while other things do render through, like text.
* font rendering (like smoothing, anti-aliasing, font-weight diffs among browsers/platforms)
* proper/consistent rendering (both in the HTML page and in alert() and similar dialogs) of certain HTML entities
* proper handling of CSS text-overflow:elipsis behavior on text
* the handling of the underline rendering for a link if some of the text inside the link is made to be bigger, smaller, or in a super- or sub-position, or positioned relatively (ie: &lt;a href="something.html">some test&lt;sup>ing&lt;/sup>text&lt;/a>)
* position:fixed – whether handled as fixed or in the same way as position absolute (unable to detect on iOS and Android)
* generally, the speed of certain native operations (like for instance: [[innerHTML vs. DOM manipulation|http://blog.stevenlevithan.com/archives/faster-than-innerhtml]]). there are many, MANY such things were people do browser forking to accomplish the same goal in all browsers, but with different techniques that are faster in one and slower in the other.
* inability to edit things in contenteditable/designMode in mobile Webkit browsers.

#### thx!
*Please edit this page to add more, or if you know of a way to detect, you can add that in.* :)

Contributors: paulirish, jaubourg, rwaldron, zachleat, snover, devongovett, rgrove, savetheclocktower, getify
