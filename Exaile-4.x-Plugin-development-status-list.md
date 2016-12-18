This page is related to [PyGI migration tasklist (GTK3 GStreamer 1.x)](https://github.com/exaile/exaile/wiki/PyGI-migration-tasklist-(GTK3-GStreamer-1.x)). While porting exaile to Gtk 3.x some plugins broke and others have possibly been broken for some time before. To contribute to this list please test your plugins and report what works or what doesn't. Make sure you watch stdout/stderr (exaile output to console) and report anything you see. You can ignore warnings about Gtk deprecations such as `xalign` for now. At some point we should disable all plugins that are not perfect (or at least good).

# The perfect
Plugins that are thoroughly tested go here, if they never failed and has no warnings or errors.
* alarmclock, console, gnomemmkeys, helloworld, history, replaygain, winmmkeys, wikipedia, equalizer
* mainmenubutton triggers [GNOME bug 765134](https://bugzilla.gnome.org/show_bug.cgi?id=765134) (fixed in GTK+ 3.20.4).
* mpris2: Missing the LoopStatus and Shuffle property change signals, which very few clients care about.

# The possibly perfect
Plugins go here if no issues were found but they were not thoroughly tested.
* audioscrobbler, cd, daapserver, daapclient, desktopcover, grouptagger, icecast, jamendo, karaoke, keybinder, lyricsmania, lyricsviewer, lyricswiki, mono, notify, notifyosd, screensaverpause, somafm
* moodbar works well but loses some features compared to the old version (e.g. waveform view). These may come back in the future if someone ports them.

# The good
Plugins go here if they mostly work.
* podcast: some tracebacks:
  ```
Traceback (most recent call last):
  File "/path/to/exaile/xl/common.py", line 213, in _idle_callback
    value = func(*args, **kwargs)
  File "/path/to/exaile/plugins/podcasts/__init__.py", line 188, in _add_to_db
    self._save_podcasts()
  File "/path/to/exaile/plugins/podcasts/__init__.py", line 234, in _save_podcasts
    h.write('%s\t%s\n' % (url, title))
UnicodeEncodeError: 'ascii' codec can't encode character u'\xeb' in position 60: ordinal not in range(128)
  ```
  and
  ```
ERROR   : Error loading podcast
Traceback (most recent call last):
  File "/path/to/exaile/plugins/podcasts/__init__.py", line 158, in _parse_podcast
    title = d['feed']['title']
  File "/path/to/exaile/plugins/podcasts/_feedparser.py", line 199, in __getitem__
    return UserDict.__getitem__(self, realkey)
KeyError: 'title'
  ```
  the latter can probably be solved by updating feedparser.
* previewdevice: UI is not pretty (box sizes change when seeking), but it works. In rare cases [conflicts with bpm](https://github.com/exaile/exaile/pull/202#discussion_r48091221) occur.
* bpm: In rare cases [conflicts with previewdevice](https://github.com/exaile/exaile/pull/202#discussion_r48091221) occur.
  * What should this plugin do? I never see any bpm counts in main window. --genodeftest
    * There is a BPM column. This plugin adds a widget (next to the volume control) to do manual BPM counting; click the Update button on every beat, then Apply to save it as a tag. To autodetect, right-click on a track &rarr; *Autodetect BPM*. --sjohannes
    * Ok, without this explanation of @sjohannes I wouldn't understand at all that you can click on the label to do manual BPM counting. This is very unintuitive. It should at least give a hint that this widget is about manually counting BPMs and how it works. Maybe add both a tooltip to BPM label and BPM button, swap event box with a button (so users see that there is something to click) and add a button for auto-counting BPM. --genodeftest
* ipconsole: Works except for colors. The ipython_view code is getting more and more outdated compared to the IPython API, so it prints various junk to the console.

# The bad
Plugins go here if they can be enabled but don't work, e.g. preferences don't show up.
* LastFM dynamic playlist: doesn't seem to work, but no errors/warnings
* Librivox: connection error, maybe API has changed?; UI needs to be ported to Gtk 3.x, is using deprecated stuff
* inhibitsuspend: UI works fine and it does inhibit suspend (Gnome 3.16, Fedora 22), but it makes exaile freeze on wakeup (after suspend while playback was paused)
* A-B Repeat: Not much warnings and no errors, but doesn't work at all.
* On Screen Display (`osd`): Can be enabled, but nothing shows up. Needs to be ported from Pixmap, starting with `__init__.py` line 238.
* Playlist analyzer:
  * uses old GtkTable (in theory aka. glade .ui file, couldn't find it in practice), might break soon
  * Traceback when saving files:
    ```
Traceback (most recent call last):
  File "exaile/plugins/playlistanalyzer/analyzer_dialog.py", line 365, in on_generate_clicked
    self.plugin.write_to_file(tmpl_data['fname'], output_uri, **kwargs)
  File "exaile/plugins/playlistanalyzer/__init__.py", line 181, in write_to_file
    with closing(outfile.replace('', False)) as fp:
TypeError: Gio.File.replace() takes exactly 5 arguments (3 given)
    ```
* Mini Mode:
  * Playlist window is only hidden when the button is clicked again (instead of hiding it on loss of focus). Workaround for #222.
  * buttons don't show any ui feedback after some actions (TODO: details unclear -- changing tracks seems to trigger this). Can't move window any more, progress bar doesn't update. Buttons still work fine.
  * Opacity setting doesn't work on startup; only works after modifying it in Prefs.
  * Doesn't work on Wayland (in what way?)
  * Traceback due to broken code:
    ```
ERROR   : Event callback exception caught!
Traceback (most recent call last):
  File "/path/to/exaile/xl/event.py", line 345, in _emit
    event.data, *cb.args, **cb.kwargs)
  File "/path/to/exaile/xlgui/widgets/playlist.py", line 1414, in on_tracks_removed
    self.remove(self.iter_nth_child(None, position))
TypeError: Argument 1 does not allow None as a value
    ```
* lastfmcovers: Doesn't fetch any covers for common albums of common artists. No error messages.

# The ugly
Plugins go here if they can't be enabled at all, even if dependencies match.

# The untested
These plugins have not been tested.
* amazoncovers, awn, bookmarks, currentsong, lastfmlove, massstorage, mpris, multialarmclock, musicbrainzcovers, shutdown, streamripper

# The parking lot
These plugins will be removed from Exaile and added to the [parking lot](https://github.com/exaile/exaile-plugin-parking-lot), as it would take significant effort to fix them.

This mostly affects plugins which depend on external libraries not yet ready for Gtk+ 3.x. Need upstream fixes or replacements.
* Contextual Info: written for an older version of webkit, plus depends on Gtk styles in a way that is now deprecated and will be difficult to support going forward. Needs a bit of love.
* iPod Support: `could not import gobject (could not find _PyGObject_API object)` since python-gpod is based on gtk2/gobject. Mixing gtk2 and gtk3 is not possible. On the [gpod website](http://www.gtkpod.org/wiki/Home) you can find GtkPod which supports Gtk3 from its 2.1.x series. It is written in C/C++ so we need bindings.
* Drop Trayicon: `could not import gobject (could not find _PyGObject_API object)`: needs to be ported, old python module "egg" does not exist any more for Gtk3
* exfalso: plugin is completely outdated.
* xkeys: [Depends on PyGtk](https://codingteam.net/project/mmkeys-f). Largely obsoleted by keybinder.