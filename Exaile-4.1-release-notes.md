**NOTE: This is a draft.**

This document details changes made to the Exaile music player between version 4.0.2 and the new version 4.1.0, released on xxxx-xx-xx.

As of this version, Exaile runs on Python 3.x instead of 2.x. This should not cause a significant impact on end users (except for installing upgraded dependencies).

If you are upgrading from Exaile 3.x, please also consult the [Exaile 4.0 release notes](https://github.com/exaile/exaile/wiki/Exaile-4.0-release-notes).


### Fixes and improvements

* The Files panel dropdown list now also lists filesystem mounts (#195).
* Fix crash when fetching covers with the Cover Manager.
* Some dialogs that were previously orphans now have parents.
* Allow `-symbolic` fallback and SVG on some icons (#690).
* Update the .mod file support to work with latest libmodplug.
* Empty search entries now show the "Search" placeholder text.
* Many accessibility issues were found (due to gla11y) and fixed (#688).
* Translation updates: Catalan, Marathi, Portuguese (Brazil), Slovenian, Spanish, Telugu.


### Dependency changes

* Exaile now depends on Python 3.6. All Python module dependencies need to be upgraded to their Python 3 versions accordingly.
