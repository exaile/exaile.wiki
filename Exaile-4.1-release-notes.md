This document details changes made on the 4.1 series of Exaile music player.

As of this version, Exaile runs on Python 3.x instead of 2.x. This should not cause a significant impact on end users (except for installing upgraded dependencies).

If you are upgrading from Exaile 3.x, please also consult the [Exaile 4.0 release notes](https://github.com/exaile/exaile/wiki/Exaile-4.0-release-notes).


### Fixes and improvements

beta1 (2020-11-22):

* Fixed an issue causing errors when running Exaile on Python 3.9 (#727).
* Fixed issue causing the Track Properties dialog to (very rarely) fail to open (#718).
* The seek time display now ignores GtkProgressBar's text formatting (#700). On the default GTK theme (Adwaita), this makes the text easier to read (higher contrast, bigger).
* The Track Properties dialog now correctly sets the parent window when opened from a panel.
* Collection Manager now displays local paths when possible instead of always URIs (#722, #723).
* Collection Manager now prevents adding the same library location twice (#724).
* The Track Properties dialog no longer changes the capitalization of known tag names (for example, ISRC used to be displayed as Isrc).
* Translations now work when running Exaile from the source directory, assuming "make locale" has been run (#695).
* Fixed segfault on Windows when pressing Open Directory on the Track Properties dialog.
* On Windows, the tray menu no longer shows up in weird places if the taskbar is not at the bottom.
* The Website link in the About dialog now works in the Windows installer distribution (#712, #714).
* Translation updates: Afrikaans, Bosnian, Catalan, Chinese (Simplified), Croatian, Czech, Danish, Dutch, English (United Kingdom), Estonian, Finnish, French, German, Italian, Marathi, Norwegian Bokmål, Polish, Portuguese, Portuguese (Brazil), Russian, Sardinian, Serbian, Spanish, Swedish, Telugu, Thai, Turkish, Vietnamese.
* Plugins:
  * **daapclient:** Now uses python-zeroconf instead of Avahi for share auto-discovery (#517, #701), making the feature available on all supported platforms.
  * **ipconsole:** Compatibility fixes for recent IPython versions (#694, #696).
  * **screensaverpause:** Xfce Screensaver is now supported (#691).
* Regression fixes (for bugs that were not present in Exaile 4.0.x):
  * Fixed bug preventing the Device Manager window from opening (#699).
  * *console* plugin: Fixed bug causing the expression printing to only work once (#693).

alpha1 (2020-03-09):

* Use Python 3.x instead of 2.x.
* The Files panel dropdown list now also lists filesystem mounts (#195).
* Fix crash when fetching covers with the Cover Manager.
* Some dialogs that were previously orphans now have parents.
* Allow `-symbolic` fallback and SVG on some icons (#690).
* Update the .mod file support to work with latest libmodplug (#677).
* Empty search entries now show the "Search" placeholder text.
* Many accessibility issues were found (due to gla11y) and fixed (#688).
* Translation updates: Catalan, Marathi, Portuguese (Brazil), Slovenian, Spanish, Telugu.


### Dependency changes

* Exaile now depends on Python 3.6 or later. All Python module dependencies need to be upgraded to their Python 3 versions accordingly.
* The **daapclient** plugin now uses python-zeroconf instead of Avahi for DAAP share auto-discovery. This is an optional dependency for the plugin (the plugin retains its required dependency on spydaap).


### Known regressions

* The **cd** plugin has lost the automatic metadata (CDDB) support because the library we were using for it is unmaintained and does not support Python 3.
  Efforts to restore this feature are tracked in #608 but they are currently stalled.
  Audio playback of CDs is not affected and continues to work as before.