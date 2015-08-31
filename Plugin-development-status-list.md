This site is related to [PyGI migration tasklist (GTK3 GStreamer 1.x)](https://github.com/exaile/exaile/wiki/PyGI-migration-tasklist-(GTK3-GStreamer-1.x)). While porting exaile to Gtk 3.x some plugins broke and others have possibly been broken for some time before. To contribute to this list please test your plugins and report what works or what doesn't. Make sure you watch stdout/stderr (exaile output to console) and report anything you see. You can ignore warnings about Gtk deprecations such as `xalign` for now. At some point we should disable all plugins that are not perfect (or at least good).

# The perfect
Plugins that are thoroughly tested go here, if they never failed and hat no warnings or errors.
* alarmclock, bpm, console, helloworld, history, mainmenubutton, replaygain, winmmkeys

# The possibly perfect
Plugins go here if no issues were found but they were not thoroughly tested.
* cd, daapserver, desktopcover, grouptagger, gnomemmkeys, icecast, jamendo, karaoke, keybinder, lastfmcovers, mono, playlistanalyzer, podcast, screensaverpause, somafm, wikipedia

# The good
Plugins go here if they mostly work.
* Enabling AudioScrobbler: Preferences Page: `TypeError: Gtk.CellLayout.pack_start() takes exactly 3 arguments (5 given)`
* previewdevice: UI is not pretty, but it functions
* A-B Repeat: I *think* it works... the control interface for it isn't particularly intuitive, and I couldn't get it to actually repeat anything. But, no errors anymore.

# The bad
Plugins go here if they can be enabled but don't work, e.g. preferences don't show up.
* LastFM dynamic playlist: doesn't seem to work, but no errors/warnings
* LyricsMania and Lyrics Wiki: both depend on Lyrics Viewer but there is no documentation for that and no way to force this dependency
* Lyrics Viewer: UI is disabled
* DAAP client: `IOError: [Errno 2] File or directory not found: '/path/to/datadir/daaphistory.dat'` when daap history file does not exist
* Librivox: connection error, maybe API has changed?; UI needs to be ported to Gtk 3.x, is using deprecated stuff
* Notify: `Invalid preferences widget: plugin/notify/attach_tray` on loading preferences page
* Mini Mode: Preferences → Controls: nothing shows up, should it?
* equalizer:
  * Doesn't scale vertically. Minimum height too much?
  * Preamp slider scrolls in 10 dB increments.
  * Frequency sliders don't actually do anything. Preamp works.
  * Old bugs: #75 (probably not relevant anymore), #104, needs stop+play cycle to enable/disable (limitation of Exaile's playback engine).
* inhibitsuspend: UI works fine and it does inhibit suspend (Gnome 3.16, Fedora 22), but it makes exaile freeze on wakeup (after suspend while playback was paused)
* IPython Console: Works fine but prints some warnings and errors.

# The ugly
Plugins go here if they can't be enabled at all, even if dependencies match.
* Notifyosd: `GObject.__init__() takes exactly 0 arguments (1 given)`
* On Screen Display: `could not convert type RectangleInt to GdkRectangle required for parameter 0`
* Moodbar: `<DrawingArea object at 0x7f0c243f03c0 (GtkDrawingArea at 0x147a700)>: unknown signal name: expose-event`

# The untested
These plugins have not been tested.
* amazoncovers, awn, bookmarks, currentsong, lastfmlove, massstorage, mpris, multialarmclock, musicbrainzcovers, shutdown, streamripper

## The parking lot
These plugins will be removed from Exaile and added to the [parking lot](https://github.com/exaile/exaile-plugin-parking-lot), as it would take significant effort to fix them.

This mostly affects plugins which depend on external libraries not yet ready for Gtk+ 3.x. Need upstream fixes or replacements.
* Contextual Info: written for an older version of webkit, plus depends on Gtk styles in a way that is now deprecated and will be difficult to support going forward. Needs a bit of love.
* iPod Support: `could not import gobject (could not find _PyGObject_API object)` since python-gpod is based on gtk2/gobject. Mixing gtk2 and gtk3 is not possible. On the [gpod website](http://www.gtkpod.org/wiki/Home) you can find GtkPod which supports Gtk3 from its 2.1.x series. It is written in C/C++ so we need bindings.
* Drop Trayicon: `could not import gobject (could not find _PyGObject_API object)`: needs to be ported, old python module "egg" does not exist any more for Gtk3
* exfalso: plugin is completely outdated.
* xkeys: requires python module `mmkeys` which does not exist on `[PyPI](https://pypi.python.org/)`. On its current [Website](https://codingteam.net/project/mmkeys-f) it looks like it depends on PyGtk so it can only be used in Gtk+ 2.x