This site is related to [PyGI migration tasklist (GTK3 GStreamer 1.x)](https://github.com/exaile/exaile/wiki/PyGI-migration-tasklist-(GTK3-GStreamer-1.x)). While porting exaile to Gtk 3.x some plugins broke and others have possibly been broken for some time before. To contribute to this list please test your plugins and report what works or what doesn't. Make sure you watch stdout/stderr (exaile output to console) and report anything you see. You can ignore warnings about Gtk deprecations such as `xalign` for now. At some point we should disable all plugins that are not perfect (or at least good).

# The perfect
Plugins that are thoroughly tested go here, if they never failed and hat no warnings or errors.
* helloworld

# The possibly perfect
Plugins go here if no issues were found but they were not thoroughly tested.
* screensaverpause (works fine for me on gnome 3.16 / Fedora 22)
* gnomemmkeys, karaoke, mono, replaygain, wikipedia, winmmkeys, console

# The good
Plugins go here if they mostly work.
* Enabling AudioScrobbler: Preferences Page: `TypeError: Gtk.CellLayout.pack_start() takes exactly 3 arguments (5 given)`
* bpm: Layout messed up. Uses deprecated stuff (e.g. VBox, Widget.size_request).

# The bad
Plugins go here if they can be enabled but don't work, e.g. preferences don't show up.
* LastFM dynamic playlist: doesn't seem to work, but no errors/warnings
* Main Menu Button: `TypeError: get_menu_position() takes exactly 3 arguments (5 given)` when opening and closing main menu
* Playlist analyzer: does not display any open playlists
* LyricsMania and Lyrics Wiki: both depend on Lyrics Viewer but there is no documentation for that and no way to force this dependency
* LyricsMania and Lyrics Wiki: both give an error message on disabling
* Lyrics Viewer: `'LyricsViewer' object has no attribute 'style_handler'` when disabling plugin
* DAAP client: `IOError: [Errno 2] File or directory not found: '/path/to/datadir/daaphistory.dat'` when daap history file does not exist
* Librivox: connection error, maybe API has changed?
* Podcast: freezes when playing audio file from podcast
* SomaFM Radio: Stuck at "Contacting SomaFM server…", unable to parse files from server
* Icecast Radio: Can't start playing from stream (TypeError)
* Notify: `Invalid preferences widget: plugin/notify/attach_tray` on loading preferences page
* Alarm clock: `Argument 0 does not allow None as a value` on disabling when an alarm is set
* Mini Mode: Preferences → Controls: nothing shows up, instead error message: `AttributeError: 'ComboBox' object has no attribute 'set_text_column'`
* Enabling plugins "Preview device", "History":
  ```
xlgui/preferences/__init__.py", line 164, in _load_plugin_pages
    stock_id[0], Gtk.IconSize.MENU)
TypeError: 'StockItem' object does not support indexing
  ```
  When restarting exaile with one of these plugins enabled it will not open the preferences panel any more.
* equalizer:
  * Doesn't scale vertically. Minimum height too much?
  * Preamp slider scroll in 10 dB increments.
  * Frequency sliders don't actually do anything. Preamp works.
  * Old bugs: #75 (probably not relevant anymore), #104, needs stop+play cycle to enable/disable (limitation of Exaile's playback engine).
* inhibitsuspend: UI works fine and it does inhibit suspend (Gnome 3.16, Fedora 22), but it makes exaile freeze on wakeup (after suspend while playback was paused)

# The ugly
Plugins go here if they can't be enabled at all, even if dependencies match.
* IPython Console: does the description miss a dependency?
* iPod Support: `could not import gobject (could not find _PyGObject_API object)`
* A-B Repeat: `'gi.repository.Gtk' object has no attribute 'Anchor'`
* Desktop Cover: `'gtk.gdk.X11Screen' object has no attribute 'get_rgba_colormap'`
* Drop Trayicon: `could not import gobject (could not find _PyGObject_API object)`
* Contextual Info: `name 'webkit' is not defined` although pywebkitgtk package is installed (Fedora 22)
* DAAP Server: `invalid syntax (server.py, line 16)`
* Notifyosd: `GObject.__init__() takes exactly 0 arguments (1 given)`
* On Screen Display: `could not convert type RectangleInt to GdkRectangle required for parameter 0`
* Moodbar: `<DrawingArea object at 0x7f0c243f03c0 (GtkDrawingArea at 0x147a700)>: unknown signal name: expose-event`
* exfalso: Completely outdated.

# The untested
These plugins have not been tested.
* amazoncovers, awn, bookmarks, cd, currentsong, grouptagger, jamendo, lastfmcovers, lastfmlove, massstorage, mpris, multialarmclock, musicbrainzcovers, shutdown, streamripper, xkeys