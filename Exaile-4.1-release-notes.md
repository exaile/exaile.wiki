This document details changes made on the 4.1 series of Exaile music player.

As of version 4.1, Exaile runs on Python 3 instead of 2.
Python 2 is no longer maintained and, even though we are currently not aware of any security issues with it that could affect Exaile, this situation may change quickly.
Therefore, users of previous versions of Exaile are recommended to upgrade to this version.

There are some issues that we have not been able to resolve in this version (see the *known issues* section), for which we would greatly appreciate code and debugging assistance.

If you are upgrading from Exaile 3.x, please also consult the [Exaile 4.0 release notes](https://github.com/exaile/exaile/wiki/Exaile-4.0-release-notes).


### Changes

4.1.4 (2025-05-24)
* Bugfix: .desktop & appdata generation (#957)
* Improvement: Support GIRepository-3.0 (#963)
* Improvement: Update appdata.xml

4.1.4-beta1 (2025-01-03):
* Bugfix: Exaile stopped playing at end of queue instead of continuing the last playlist (#904)
* Bugfix: xl/common: open_file_directory: Don't error if passed a root directory
* Bugfix: Don't remove tracks twice during scan (#917)
* Bugfix: Create really unique engine names to prevent PulseAudio from remember last volume set (#913)
* Bugfix: Queue page breaks when all tracks is removed (#919)
* Bugfix: Library scan freezes when scanning corrupt wav files (#938)
* Bugfix: Disable track fading when playing track without known length (#942)
* Bugfix: Queue repeats first two tracks over and over again (#946)
* Usability: Fix Settings > Playback > Fade spinner displacement (#908)
* Improvement: Bump pyinstaller from 5.7 to 5.13.1 in /tools/installer
* Improvement: generate-completion: Replace pipes.quote with shlex.quote (compatibility to Python 3.13)
* Improvement: Replace AU metadata parser (compatibility to Python 3.13)
* Improvement: added support for webm videos in files panel (#940)
* Plugins:
  * **shutdown**: 
    * New option just to close Exaile instead of shut down all (#900)
    * Add preferences for activation by default and timeout (#911)
  * **customcollectionorders**: New plugin to add custom orders to the collection panel (#899)
  * **history**: Several improvements (#925)


4.1.3 (2023-08-03):
* Adding support for tagging aac files with id3 tags (#852)
* Change flac/ogg metadata handling for bpm and comment (#871)
* Adding a message window to inform about changes regarding the tagging (#877)
* Bugfix: Adding of unsupported file types will be prevented (#885)
* Plugins:
  * **cd**: Bugfixes (#872, #874)
  * **icecast**: Use https connection(#881)
  * **wikipedia**: Use Webkit2 API 4.1 if available (#888)
  * **jamendo**: removed (#882)


4.1.3-beta3 (2023-04-01):

* Bugfix: Missing module pynput on Windows
* Bugfix: Tags could not be written in some situations (#863)
* Bugfix: Not playing streams on Windows (#870)
* Plugins:
  * **bpm**: Confirmation on manually setting the bpm can be disabled (#717)
  * **lyricsmania**: First line of lyrics is shown (#860)
  * **icecast**: Caching of stations on Windows (#865)
  * **streamripper**: custom user agent and event handling (#868)

4.1.3-beta2 (2023-03-03):

* Bugfix: Not starting on Windows because of missing stdout and stderr (#859)

4.1.3-beta1 (2023-03-03):

* When playing a stream the artist tag is correctly set upon change (#812)
* BerkeleyDB is used instead of bsddb, if available (#770)
* Some improvements to playlists view and query view (#782, #820, #821, #825)
* Plugin handling (#792)
  * Users can override built-in plugins with newer versions and remove the overrides as well
  * Users can remove custom installed plugins via plugin manager
* Fixed a bug that prevents Exaile from starting hidden (#831)
* Added preference to remove a track from queue after playing (#808, #662)
* Fixing bug that shows hidden preferences after switching pages in the preferences (#855)
* Track start and end is now triggered also for streams
* AppData files now uses more translations (#826)
* Exaile is now available on FlatHub
* Experimental: Read from and write rating to audio file metadata (#218) 
* Translation updates: Portuguese (Brazil), Chinese (Simplified), Occidental, Russian, Turkish, Korean, Spanish
* Plugins:
  * **lyricwiki:** Removed (#835)
  * **cd:** Now using libdiscid and musicbrainz (#824)
  * **icecast**: Working again
  * **winmmkeys**: Now using pynput (#848)

4.1.2 (2022-08-09):

* Tests do not depend on mox3 anymore.
* The full test suite can now run with no unexpected failures on Windows or as root.
* When running tests with `make test`, `PYTHONPATH` is now only prepended to, instead of being replaced.
* Translation updates: Arabic, Catalan, Chinese (Simplified), Croatian, Estonian, French, Galician, German, Polish, Portuguese (Brazil), Russian, Spanish.
* Regression fixes (for bugs that were not present in Exaile 4.1.1):
  * Track counts in the status bar no longer show up as "%d" (#809).
  * Fixed error when attempting to load some UI elements, e.g. the Preferences page for the *replaygain* plugin.

4.1.2-beta1 (2022-02-25):

* Fixed sorting on Rating column when there are unrated tracks (#762).
* Fixed a bug causing the tracklist to scroll to the top when adding or reordering tracks (#685, #766).
* Fixed a bug causing the window title to not update on track change if the current track has been paused (#572, #779, #780).
* The status bar can now be hidden (#616, #794).
* The stop button does not move around anymore when hovered for the first time (#571, #780).
* Fixed error if files are removed during scan (#764, #765).
* Playlist columns are added next to the currently selected column (#322, #807).
* The status bar now does not ignore zero track counts; they are displayed as normal (#802).
* Log files are now created only when/if we write something to it (#769, #790).
* Fixed test failures on newer GLib (#750, #751).
* Fixed test warnings (#786).
* New callback while installing plugins (#788).
* Worked around potential hang when running tests (#783), possibly due to a [bug on GLib < 2.70.3](https://gitlab.gnome.org/GNOME/glib/-/issues/2506).
  Technically it can happen when running any GStreamer app but so far we've only observed this on GitHub Actions (and only on recent OSes), so we don't apply this workaround to Exaile itself.
* The *install* makefile target now preserves file timestamps (requires `install -p`).
* A lot of UI strings were mistakenly not marked as translatable; this has been fixed (#800).
* The status bar track counts are now translated using *ngettext* for proper internationalization.
* Translations are now available on Windows (#800).
* Translation updates: Arabic, Chinese (Simplified), Croatian, English (Australia), Estonian, Finnish, Indonesian, Marathi, Norwegian Bokmål, Portuguese, Portuguese (Brazil), Russian, Sinhala.
* Plugins:
  * **inhibitsuspend:** Added support for Sway (#768).
  * **notify**: Fixed wrong text: "by {album}" should be "from {album}".
  * **previewdevice:** Will be shown after disabling and enabling again (#777, #778).
  * **quickbuttons:** This is a new plugin providing quick shortcuts to some settings.

4.1.1 (2021-03-28):

* Restored Python 3.6 compatibility, broken since 4.1.0-beta1 (#749).
* The last playlist export directory is now saved between calls and between sessions (#745, #747).
* Added tooltip text to the Clear buttons in the Properties dialog (#744).
* Plugins:
  * **console:** When encountering a very long "word", the console will now wrap between characters instead of widening the window to fit the word.
  * **grouptagger:** Fixed i18n issues in some strings. Translations for these strings may be broken until they are updated.
* Translation updates: Catalan, Croatian, Greek, Sinhala, Spanish.

4.1.0 (2021-02-14):

* Translation updates: Estonian, Greek, Norwegian Bokmål, Occidental, Russian.
* Plugins:
  * **moodbar:** Restored compatibility with the previewdevice plugin.
* Regression fixes (for bugs that were not present in Exaile 4.0.x):
  * *moodbar* plugin: Make this work again.
  * *notify* plugin: Fixed incompatibility with Python >=3.8 (#742).

4.1.0-rc1 (2021-01-08):

* Fixed running the test suite on non-English locales (#735, #736).
* Translation updates: Estonian, French, Italian.

4.1.0-beta1 (2020-11-22):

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
  * Fixed an issue causing errors when running Exaile on Python 3.9 (#727).
  * Fixed bug preventing the Device Manager window from opening (#699).
  * *console* plugin: Fixed bug causing the expression printing to only work once (#693).

4.1.0-alpha1 (2020-03-09):

* Use Python 3.x instead of 2.x.
* The Files panel dropdown list now also lists filesystem mounts (#195).
* Fix crash when fetching covers with the Cover Manager.
* Some dialogs that were previously orphans now have parents.
* Allow `-symbolic` fallback and SVG on some icons (#690).
* Update the .mod file support to work with latest libmodplug (#677).
* Empty search entries now show the "Search" placeholder text.
* Many accessibility issues were found (due to gla11y) and fixed (#688).
* Translation updates: Catalan, Marathi, Portuguese (Brazil), Slovenian, Spanish, Telugu.


### Known issues

* Playing a network stream may cause Exaile to segfault in some environments ([#737](https://github.com/exaile/exaile/issues/737)).
  So far this has been observed on a Debian-based OS and only when not running on GNOME.
  This issue also affects software other than Exaile (see [Debian bug #970687](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=970687)), and is possibly a libproxy bug.
* The **cd** plugin has lost automatic metadata (CDDB) support because the library we were using for it is unmaintained and does not support Python 3.
  Efforts to restore this feature are tracked in [#608](https://github.com/exaile/exaile/issues/608) but they are currently stalled.
  Audio playback of CDs is not affected and continues to work as before.


### For packagers

* Exaile now depends on Python 3.6 or later. All Python module dependencies need to be upgraded to their Python 3 versions accordingly.
* The **daapclient** plugin now uses python-zeroconf instead of Avahi for DAAP share auto-discovery.
  This is an optional dependency for the plugin (the plugin retains its required dependency on spydaap).
* Due to the aforementioned issue related to CDDB support in the **cd** plugin, Python-CDDB (a.k.a. PyCDDB) is not used anymore.
* As of version 4.1.2, the makefile's *install* target requires `install -p` to preserve timestamps. If this is not available in your OS, please let us know and we can try to find a workaround.
* As of version 4.1.2, the tests do not depend on mox3 anymore.