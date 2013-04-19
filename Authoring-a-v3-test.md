In Modernizr 3, we use new format for the Modernizr tests.

In short:

* Wrap it in a `define()`
* Use appropriate dependencies, e.g. `Modernizr`, `testAllProps`, `testStyles`, `createElement`, `docElement`, `is`, etc
* `Modernizr.addTest()` and `Modernizr.addAsyncTest()` should still be called on the `Modernizr` object
* Add it to the correct location inside of `/feature-detects/` and its subfolders.
* Put the comments in a metadata block format (reference links should be in there)

[Take a look at the backgroundsize test for a strong example](https://github.com/Modernizr/Modernizr/blob/master/feature-detects/css/backgroundsize.js)
