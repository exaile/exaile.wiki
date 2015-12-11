This page lists some long-term tasks which should probably be done after GI/Gtk3 migration:

* [ ] migrate to Python 3
* [ ] redesign preferences page, see [#106](https://github.com/exaile/exaile/pull/106#issuecomment-112257254) and [#117](https://github.com/exaile/exaile/issues/117#issuecomment-114544119) for reasons why.
* [ ] Add more unit tests, and pull request builder
* [ ] get rid of everything deprecated in Gtk 3.x to prepare for Gtk 4. There will be API changes (deprecations, breaks?) because parts of Exaile's API e.g. based on GtkStock, which is deprecated.
  * [ ] xlgui/widgets/rating: `paint_focus()` is deprecated. Use `gtk_render_focus()` instead.
  * [ ] `GtkWidget.get_style()` is deprecated. Use `GtkStyleContext` instead.
  * [ ] `GtkWidget.modify_*()` is deprecated. There is no real replacement.
  * [ ] `rc_parse_string()` is deprecated. Use a custom `GtkStyleProvider` instead.
  * [ ] Stock items are [deprecated](https://docs.google.com/document/d/1KCVPoYQBqMbDP11tHPpjW6uaEHrvLUmcDPqKAppCY8o/pub)... might want to put this off for a while
  * [ ] GtkImageMenuItem has been deprecated in Gtk 3.10. Get rid of its usage or build a replacement
  * [ ] Code: Deprecation of GtkHBox, GtkVBox, GtkHButtonBox, GtkVButtonBox, GtkTable, GtkHSeparator, GtkVSeparator, GtkHScale, GtkVScale, GtkHPaned, GtkVPaned, GtkAlignment, GtkStock (including stock icons), GtkComboBoxEntry
  * [ ] Code: deprecation of some ui properties like xalign, yalign, xpad, ypad (not everywhere)
  * [ ] glade files: GtkTable is deprecated, replace it (this includes some work in python code)
  * On Fedora stable you might want to set the `G_ENABLE_DIAGNOSTIC` environment variable to test this since Glib warnings are disabled by default on Fedora. See [this commit](http://pkgs.fedoraproject.org/cgit/glib2.git/commit/?h=f22&id=bdab866334343601ca6b92e23029b4bd78ca6de6).
* [ ] clean up code
  * [ ] marginalize usage of numeric constants instead of their enum (see [#156](https://github.com/exaile/exaile/issues/156#issuecomment-149591165)).
  * [ ] try replacing the `button-press` event by `popup` event where possible (see [#156](https://github.com/exaile/exaile/issues/156#issuecomment-149591165)).
* [ ] port to GtkApplication
  * [ ] Plugin inhibitsuspend doesn't need to do fancy dbus stuff any more but can rely on Gtk.Application.inhibit()

Notes:
To mark deprecations, this could be helpful: https://wiki.python.org/moin/PythonDecoratorLibrary#Generating_Deprecation_Warnings

An older version of this list is in exaile/FUTURE and should probably be updated…