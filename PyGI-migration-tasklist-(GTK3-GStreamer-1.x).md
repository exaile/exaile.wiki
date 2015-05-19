Check out our progress on the ['gi' branch](https://github.com/exaile/exaile/tree/gi) on github. Feel free to fork and make pull requests!

Bug report that started this all: https://github.com/exaile/exaile/issues/3

Helpful thoughts:
* On GTK 3.14+, hit CTRL-SHIFT-D or CTRL-SHIFT-I to bring up GtkInspector to help debug UI problems
* Documentations: [GTK+](https://developer.gnome.org/gtk3/stable/index.html), [PyGI-Gtk](https://lazka.github.io/pgi-docs/#Gtk-3.0)
* Converting files to Gtk3: [pygi-convert.sh](https://git.gnome.org/browse/pygobject/tree/pygi-convert.sh)
  * [I ran this on the whole tree](https://github.com/exaile/exaile/pull/91)

Stuff @sjohannes is doing:
* [x] UI launches now via pygtkcompat
* [x] Make tracklist tabs reasonably sized
  * [ ] Still need to fit more tracklist tabs somehow. On Windows they're displayed in Tahoma bold 13pt (WTF?).
* [ ] Make panel tabs reasonably sized - Adwaita gives too much horizontal padding to tabs
* [ ] Fix re-emitting events: `x.emit('...', e)` doesn't work

Stuff @virtuald is doing:
* [X] Look at the [patch](https://github.com/thiblahute/exaile/commit/d6e0a1587b3329c0dcdb5d5a0ae8f71fa51bf149) from @thiblahute to see if it has useful fixes
* [X] Fixing various preferences dialog bugs
* [X] Implementing GTK template thing that @mathbr mentioned to simplify composite widget development (see my [github repo](https://github.com/virtuald/pygi-composite-templates), will copy into Exaile repo too)
* [ ] Porting some widgets to use the template thing

Stuff @fidencio is doing:
* [ ] gtk3-ize xlgui/properties.py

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
* [ ] Fix Windows installer to use the [all-in-one installer](http://sourceforge.net/projects/pygobjectwin32/files/)
* [ ] Update installation docs, remove 0.10 references

Bugs we're aware of:
* [ ] Audio seek bar doesn't seem to work?
* [ ] Drag and drop has various errors (maybe time to get rid of legacy stuff?)
* [ ] right click on file, Properties doesn't load (bad glade UI file)
* [ ] segfault on Linux when using the `View -> Columns` menu item
* [ ] Transparency doesn't work
* [ ] ClickableCellRenderer doesn't work, looks like pixbuf isn't set unless you set it?:
```
Traceback (most recent call last):
  File "xlgui/widgets/common.py", line 548, in do_activate
    pixbuf_width = self.props.pixbuf.get_width()
AttributeError: 'NoneType' object has no attribute 'get_width'
```
* 