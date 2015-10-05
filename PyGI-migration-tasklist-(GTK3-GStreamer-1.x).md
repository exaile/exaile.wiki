Check out our progress on the ['gi' branch](https://github.com/exaile/exaile/tree/gi) on github. Feel free to fork and make pull requests! As always, we're around in [IRC](irc://irc.freenode.net/exaile), but response time may be slow.

Bug report that started this all: https://github.com/exaile/exaile/issues/3

### Helpful thoughts
* On GTK 3.14+, hit CTRL-SHIFT-D or CTRL-SHIFT-I to bring up GtkInspector to help debug UI problems. If the hotkeys don't work, run Exaile with `GTK_DEBUG=interactive`.
* Documentations: [GTK+](https://developer.gnome.org/gtk3/stable/index.html), [PyGI-Gtk](https://lazka.github.io/pgi-docs/#Gtk-3.0). Alternatively you can install [devhelp](https://wiki.gnome.org/Apps/Devhelp) from your favorite linux distribution package manager.
* Converting files to Gtk3: [pygi-convert.sh](https://git.gnome.org/browse/pygobject/tree/pygi-convert.sh)
  * [I ran this on the whole tree](https://github.com/exaile/exaile/pull/91)
* A GStreamer debugger is in the works: http://www.cookandcommit.eu/2015/06/gstreamer-debugger-introduction.html

### Work

#### Stuff @sjohannes is doing
* [x] UI launches now via pygtkcompat.
* [x] Review, fix, and test the mass-rename branch.
* [x] Decrease size of tracklist tabs.
  * [ ] The default font in Windows is too wide (Tahoma bold 10pt). Maybe force non-bold?
  * [ ] We've actually increased the padding size on themes that don't have crazy padding. Can we use the smaller value?
  * [ ] If the tab bar is moved to the left/right, it looks terrible.
* [x] Decrease size of panel tabs.
* [ ] Rewrite Moodbar - WIP in `new-moodbar` branch.
  * [x] Port to Cairo.
    * [ ] Remaining features to port: waveform, darken.
  * [ ] Refactor code to make it easier to use different visualisations and cache formats.
  * [ ] Future: Split off the Gst1 Moodbar code from Clementine and turn it into a library or executable. Have code, need to publish.
* [x] Check effects of not having utf-8 as `sys.getdefaultencoding()` (see *Encoding issues* below). Symptom: `UnicodeDecodeError` or `UnicodeEncodeError`. Known occurrences:
  * [x] Files panel (xlgui/panel/files)
  * [x] Track info area (xlgui/widgets/info)
  * [x] Saving tracklists at exit
  * [x] strxfrm used a few times in preferences/{\__init__,plugin} - probably easiest to test with non-latin locale
  * [x] Lyrics plugin
* [x] Experimental [VLC engine](https://github.com/exaile/exaile/compare/gi...sjohannes:vlc).

#### Stuff @virtuald is doing
* [X] Look at the [patch](https://github.com/thiblahute/exaile/commit/d6e0a1587b3329c0dcdb5d5a0ae8f71fa51bf149) from @thiblahute to see if it has useful fixes
* [X] Fixing various preferences dialog bugs
* [X] Implementing GTK template thing that @mathbr mentioned to simplify composite widget development (see my [github repo](https://github.com/virtuald/pygi-composite-templates), will copy into Exaile repo too)
* [X] Double-clicking cover doesn't work
* [X] segfault on Linux when using the `View -> Columns` menu item
* [X] Smart Playlist editor is broken
* [X] Audio seek bar doesn't work
  * Doesn't seem to be receiving mouse events, probably needs to be placed in an EventBox, Gtk3 seems to be stricter about that sort of thing
  * Replace GtkProgressBar by a GtkScale? NO. 
* [x] Fix re-emitting events: `x.emit('...', e)`
  * Easy to fix: just do `x.emit('...', e.copy())` and it should work...
  * see dac2c9b58de0da2a27b8d603d963563de332edc4
* [ ] Porting some widgets to use the template thing
* [X] Rewrite the audio system
  * Removing normal/unified engine distinctions, only one engine remains
  * Supports all the things
  * [X] Ensure that audio outputs can still be switched on the fly
    * [X] Figure out how this works. [GST documentation](http://gstreamer.freedesktop.org/data/doc/gstreamer/head/gstreamer/html/gstreamer-GstDeviceMonitor.html)
* [X] Make sure that multiple audio outputs still work (Preview device)
  * [X] [Patch for directsoundsink plugin to support setting the device](https://bugzilla.gnome.org/show_bug.cgi?id=753670)
* [X] {get,set}_data - gone, see

#### Stuff @fidencio is doing:
* [x] right click on file, Properties doesn't load (bad glade UI file)
* [x] gtk3-ize xlgui/properties.py
* [x] Fix export playlist
* [x] Fix import playlist

#### Stuff [@genodeftest](https://github.com/genodeftest/exaile/tree/gi) is doing:
* [x] migration to Gtk 3.10: Deprecation of GtkHBox, GtkVBox, GtkHButtonBox, GtkVButtonBox, GtkHSeparator, GtkVSeparator, GtkAlignment, GtkTable, GtkStock (including stock icons), GtkMisc:xalign, GtkMisc:yalign, GtkMisc:xpad, GtkMisc:ypad; a little bit of cleanup
  * [x] Glade file migration (main), see [#101](https://github.com/exaile/exaile/pull/101) and [#102](https://github.com/exaile/exaile/pull/102)
  * [x] plugin glade files, see [#105](https://github.com/exaile/exaile/pull/105)
* [x] The left tabbar on the main UI is hidden if the Sizer is too small
  * added an implicit minimum size for both sides of the pane. Same fix for preferences dialog
  * partially done, see above

### Stuff nobody is doing yet
* [ ] Update documentation and special files like README and INSTALLATION
* [ ] Fix Windows installer to use the [all-in-one installer](http://sourceforge.net/projects/pygobjectwin32/files/)

#### GtkBuilder/Glade file migration to 3.x:
* [X] data/ui/preferences, data/ui/panels, data/ui/widgets, data/ui/about_dialog.ui
* [X] Plugins complete: GroupTagger, LyricsWiki, BPM
* [ ] Add more glade implementations to replace handcoded stuff?
  * [ ] [@genodeftest](https://github.com/genodeftest) would like to do some glade work if you tell him what to do

#### GStreamer
* [ ] Update installation docs, remove 0.10 references

#### GTK3
* [x] Fix the IPython Console plugin.
  * [ ] Prefs still broken.
* [ ] "Collection is empty" message should be centered vertically.
* [ ] Pixmap is gone: OSD, xlgui/icons
* [ ] Stock items are [deprecated](https://docs.google.com/document/d/1KCVPoYQBqMbDP11tHPpjW6uaEHrvLUmcDPqKAppCY8o/pub)... might want to put this off for a while
* [ ] GtkImageMenuItem has been deprecated in Gtk 3.10. Get rid of its usage or build a replacement
* [ ] Code: Deprecation of GtkHBox, GtkVBox, GtkHButtonBox, GtkVButtonBox, GtkTable, GtkHSeparator, GtkVSeparator, GtkHScale, GtkVScale, GtkHPaned, GtkVPaned, GtkAlignment, GtkStock (including stock icons), GtkComboBoxEntry
* [ ] Code: deprecation of some ui properties like xalign, yalign, xpad, ypad (not everywhere)
* [ ] glade files: GtkTable is deprecated, replace it (this includes some work in python code)
* [ ] `TypeError: get_menu_position() takes exactly 3 arguments (5 given)` when activating tray menu on Gtk 3.16 due to API break. See #112 for a possible solution and more details.

### Bugs we're aware of
* [ ] Playlist search freezes (regression introduced?)
* [ ] Some plugins are broken, see [Plugin development status list](https://github.com/exaile/exaile/wiki/Plugin-development-status-list) for details
* [ ] Empty Collections panel (from searching for a nonexistent track) has a blank tooltip.
* [ ] Drag and drop has various errors (maybe time to get rid of legacy stuff?)
  * [X] Most of the issues are fixed.
  * [ ] Drag icon (when dragging multiple albums) causes an error.
* [ ] Shuffle and Repeat buttons don't show the popup menu.
  * they could be replaced by a GtkPopover with GtkPopoverMenu
* [X] Rating bar in context menu of tracks does not work (GdkEvent stuff)
* [ ] Tag editor: the "apply to all" toggle buttons are too large.
* [ ] In tag editor, the "apply to all" checkbutton icons are too large
* [ ] Transparency doesn't work 
* [ ] xlgui/preferences/widgets: enable_model_drag_{source,dest} - may need Gtk.TargetEntry.new
* [X] Scrolling on Mute button does not change volume
* [ ] ClickableCellRenderer doesn't work, looks like pixbuf isn't set unless you set it?:
* [ ] Reading WAV metadata is broken, (re-)scanning collection gives an error. See [#101](https://github.com/exaile/exaile/pull/101#issue-85805633)
```pytb
Traceback (most recent call last):
  File "xlgui/widgets/common.py", line 548, in do_activate
    pixbuf_width = self.props.pixbuf.get_width()
AttributeError: 'NoneType' object has no attribute 'get_width'
```


## Encoding issues

PyGTK and pygtkcompat set the system default encoding (`sys.getdefaultencoding()`) to `utf-8`. Since moving to pure PyGI, we are getting the original value, which in sjohannes's system is `ascii` (even though the locale uses utf-8). This causes problems with `locale.strxfrm` ([Python bug](https://bugs.python.org/issue2481) reported in 2008) and `str.decode`, and maybe other things. This often breaks exaile if loading a playlist containing one single non-ascii character.

    >>> import locale, sys
    >>> sys.getdefaultencoding()
    'ascii'
    >>> locale.strxfrm(u'\xe4')
    Traceback (most recent call last):
      File "<stdin>", line 1, in <module>
    UnicodeEncodeError: 'ascii' codec can't encode character u'\xe4' in position 0: ordinal not in range(128)
    >>> u'\xe4'.encode('utf-8').decode()
    Traceback (most recent call last):
      File "<stdin>", line 1, in <module>
    UnicodeDecodeError: 'ascii' codec can't decode byte 0xc3 in position 0: ordinal not in range(128)
    >>> import gtk
    >>> sys.getdefaultencoding()
    'utf-8'
    >>> locale.strxfrm(u'\xe4')
    '\x0c\x01\x11\x01\t'
    >>> u'\xe4'.encode('utf-8').decode()
    u'\xe4'

The above is currently true for Python 2.7x ie, site.py sets default to 'ascii' and sys.getdefaultencoding() returns the same value without importing gtk.  Changing site.py default to 'utf-8' is a potential workaround; the above sequence will then return 'utf-8' or whatever is set as default and works as long as related tools/IDEs are also set for the same default encoding.

Python 3.x does not have the setencoding() function in site.py and returns the default locale as the encoding with no fiddling.

    $ python3.4
    Python 3.4.3 (default, May 31 2015, 20:31:02) 
    [GCC 4.9.2] on linux
    Type "help", "copyright", "credits" or "license" for more information.
    >>> import sys
    >>> sys.getdefaultencoding()
    'utf-8'
    >>> 

Note this isn't new, the same problem exists on Trac if there's a non-ascii character in a git commit message; the timeline view will blow up with the same "ordinal not in range(128)" error.