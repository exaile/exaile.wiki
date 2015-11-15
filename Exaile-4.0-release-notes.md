**NOTE: This is a draft.**

The major change in Exaile 4 is that it now uses GTK+ 3 and GStreamer 1. As a result of the UI toolkit upgrade, Exaile 4 looks slightly different to previous versions.

You may find that some UI components are now larger than you are used to. Some of these are unavoidable in GTK+ 3, but we are actively trying to keep them under control so Exaile can still be used without increasing the window size too much.

**[Anything to say about the new engine?]**

The upgrade to GTK+ 3 and GStreamer 1 requires us to adopt the new PyGObject API (PyGI), which is incompatible with some code and libraries that we were using. As a result, some of our plugins that are particularly difficult to port have been removed in this release.


### General changes

* Exaile now depends on GTK+ >=3.10 and GStreamer >=1.4.
* The Python version requirement has been bumped up to 2.7.
* Exaile's playback engine has been rewritten. There is only one engine now, which supports gapless, fade in/out, and crossfade features (the latter is still experimental).


### Fixes and improvements

* On RTL locales, keep playback controls in LTR order (#144).
* Disallow scrolling on numeric tags in the tag editor (#6).
* Ogg Opus tags can now be read correctly (#150).
* Show loading indicator when opening large playlists (#135).
* Fixed tracklist selection when a new track plays while the tracklist is being filtered (#80).
* New tracklist column: Year (#127).


### Plugins

* **equalizer** presets have been normalized so they are of somewhat similar loudness (#104). Existing configs may not be affected.
* The **bpm** plugin can detect track BPMs using GStreamer's *bpmdetect* element.
* New plugin: **keybinder**. It allows you to use multimedia keyboard keys to control Exaile's playback. The plugin requires libkeybinder3.
  * The **xkeys** plugin, which provided the same functionality, has been removed.
* The **moodbar** plugin has been rewritten to use the GTK+ 3 drawing system. However, some visualization options have not been reimplemented.
  * It also now plays nice with the **previewdevice** plugin (#81). **[Note: this is re-broken with the rewrite.]**
* The **contextinfo**, **droptrayicon**, and **ipod** plugins have been removed because they are not compatible with the new PyGObject API.
* The **exfalso** plugin has been removed because it has not worked with up-to-date versions of Ex Falso for a while now.

Any help in porting forward some of the removed plugins and functionalities will be appreciated.


### For package maintainers

* Some of the Makefile variables have changed. Some are now not configurable through environment variables, but rather have to be passed in to the `make` command (e.g. `make FOO=1` instead of `FOO=1 make`). Please let us know if this is inconvenient to use in your packaging system.
* There is a new MANPREFIX variable to set where manpages are installed (#70).