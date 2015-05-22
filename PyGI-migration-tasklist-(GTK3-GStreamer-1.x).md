Check out our progress on the ['gi' branch](https://github.com/exaile/exaile/tree/gi) on github. Feel free to fork and make pull requests!

Bug report that started this all: https://github.com/exaile/exaile/issues/3

Helpful thoughts:
* On GTK 3.14+, hit CTRL-SHIFT-D or CTRL-SHIFT-I to bring up GtkInspector to help debug UI problems
* Documentations: [GTK+](https://developer.gnome.org/gtk3/stable/index.html), [PyGI-Gtk](https://lazka.github.io/pgi-docs/#Gtk-3.0)
* Converting files to Gtk3: [pygi-convert.sh](https://git.gnome.org/browse/pygobject/tree/pygi-convert.sh)
  * [I ran this on the whole tree](https://github.com/exaile/exaile/pull/91)

Stuff @sjohannes is doing:
* [x] UI launches now via pygtkcompat
* [x] Review, fix, and test the mass-rename branch.
* [x] Make tracklist tabs reasonably sized
  * [ ] Still need to fit more tracklist tabs somehow. On Windows they're displayed in Tahoma bold 13pt (WTF?).
* [ ] Make panel tabs reasonably sized - Adwaita gives too much horizontal padding to tabs
* [ ] Fix re-emitting events: `x.emit('...', e)` doesn't work
* [ ] Rewrite Moodbar
  * [ ] Port to Cairo - I have a basic widget working, might not bother porting the fancier effects/options.
  * [ ] Move the Moodbar app off Gst 0.10 - Clementine has a version for Gst 1, but has no executable.
  * [ ] Make cache compatible with Clementine? Their cache format is overly complicated, but I think I've figured out most of it. Unfortunately we'll lose human-readability for the filenames.
* [ ] Check effects of not having utf-8 as `sys.getdefaultencoding()` (see *Encoding issues* below). Symptom: `UnicodeDecodeError: 'ascii' codec ...`. Known occurrences:
  * [x] Files panel (xlgui/panel/files)
  * [ ] Track info area (xlgui/widgets/info)
  * [ ] strxfrm used a few times in preferences/{\__init__,plugin} - probably easiest to test with non-latin locale
  * [ ] Loading tracklists at startup

Stuff @virtuald is doing:
* [X] Look at the [patch](https://github.com/thiblahute/exaile/commit/d6e0a1587b3329c0dcdb5d5a0ae8f71fa51bf149) from @thiblahute to see if it has useful fixes
* [X] Fixing various preferences dialog bugs
* [X] Implementing GTK template thing that @mathbr mentioned to simplify composite widget development (see my [github repo](https://github.com/virtuald/pygi-composite-templates), will copy into Exaile repo too)
* [ ] Porting some widgets to use the template thing

Stuff @fidencio is doing:
* [x] right click on file, Properties doesn't load (bad glade UI file)
* [x] gtk3-ize xlgui/properties.py
* [x] Fix export playlist
* [x] Fix import playlist
* [ ] segfault on Linux when using the `View -> Columns` menu item

GtkBuilder/Glade file migration to 3.x:
* [X] data/ui/preferences, data/ui/panels, data/ui/widgets, data/ui/about_dialog.ui
* [X] Plugins complete: GroupTagger, LyricsWiki
* [ ] Lots more!
* [ ] Add more glade implementations to replace handcoded stuff?

Stuff nobody is doing yet:
* [ ] Fix Unified engine (works on Linux & Windows for sjohannes, somewhat broken for virtuald)
* [ ] Fix Normal engine (maybe)
* [ ] Fix Unified engine quirks
  * [ ] Doesn't always transition tracks for me
* [ ] Rewrite the audio system (keeping only one engine)?
* [ ] Ensure that audio outputs can still be switched on the fly
  * [ ] Figure out how this works. [GST documentation](http://gstreamer.freedesktop.org/data/doc/gstreamer/head/gstreamer/html/gstreamer-GstDeviceMonitor.html)
* [ ] Make sure that multiple audio outputs still work (Preview device)
* [ ] Fix the IPython Console plugin. In the meantime, use the Simple Console plugin.
* [ ] Webkit upgrades: ContextInfo plugin, Wikipedia plugin
* [ ] Pixmap is gone: OSD, Moodbar, xlgui/icons
* [ ] Fix Windows installer to use the [all-in-one installer](http://sourceforge.net/projects/pygobjectwin32/files/)
* [ ] Update installation docs, remove 0.10 references
* [ ] Stock items are [deprecated](https://docs.google.com/document/d/1KCVPoYQBqMbDP11tHPpjW6uaEHrvLUmcDPqKAppCY8o/pub)... might want to put this off for awhile

Bugs we're aware of:
* [ ] Audio seek bar doesn't seem to work?
* [ ] Drag and drop has various errors (maybe time to get rid of legacy stuff?)
* [ ] Shuffle and Repeat buttons don't show the popup menu.
* [ ] Transparency doesn't work
* [ ] {get,set}_data - gone
* [ ] xlgui/preferences/widgets: enable_model_drag_{source,dest} - may need Gtk.TargetEntry.new
* [ ] Scrolling on Mute button does not change volume ([tracking PyGObject bug](https://bugzilla.gnome.org/show_bug.cgi?id=749713))
  * [X] Temporary fix in place
* [ ] ClickableCellRenderer doesn't work, looks like pixbuf isn't set unless you set it?:
```
Traceback (most recent call last):
  File "xlgui/widgets/common.py", line 548, in do_activate
    pixbuf_width = self.props.pixbuf.get_width()
AttributeError: 'NoneType' object has no attribute 'get_width'
```
* [ ] Double-clicking cover doesn't work:
```
Traceback (most recent call last):                                                                                      
  File "xlgui/cover.py", line 670, in do_button_press_event                                       
    self.show_cover()                                                                                                   
  File "xlgui/cover.py", line 605, in show_cover                                                  
    self.__track.get_tag_display('album'), savedir)                                                                     
  File "xlgui/cover.py", line 820, in __init__                                                    
    self.cover_window_height = 500 + self.toolbar.size_request()[1] + \                                                 
TypeError: 'Requisition' object does not support indexing
```


## Encoding issues

PyGTK and pygtkcompat set the system default encoding (`sys.getdefaultencoding()`) to `utf-8`. Since moving to pure PyGI, we are getting the original value, which in sjohannes's system is `ascii` (even though the locale uses utf-8). This causes problems with `locale.strxfrm` ([Python bug](https://bugs.python.org/issue2481) reported in 2008) and `str.decode`, and maybe other things.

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