This page lists some long-term tasks which should probably be done after GI/Gtk3 migration:

* [ ] migrate to Python 3
* [ ] fix or remove CollectionToolTip → TrackListToolTip → TrackListInfoPane → xlgui/widgets/info.py
  * relies on GtkTable, deprecated (Gtk2 only) Pango features and probably other stuff too
* [ ] redesign preferences page, see [#106](https://github.com/exaile/exaile/pull/106#issuecomment-112257254) and [#117](https://github.com/exaile/exaile/issues/117#issuecomment-114544119) for reasons why.
* [ ] Add more unit tests, and pull request builder
* [ ] get rid of everything deprecated in Gtk 3.x to prepare for Gtk 4. There will be API changes (deprecations, breaks?) because parts of Exaile's API e.g. based on GtkStock, which is deprecated.
  * [ ] Style-related changes. Might wait until Gtk 3.20 or 3.22 is out since there are some changes in Gtk to be expected
    * [ ] Use a custom GtkStyleProvider instead of
      * [ ] `GtkWidget.modify_*()` is deprecated.
      * [ ] `rc_parse_string()` is deprecated.
    * [ ] xlgui/widgets/rating: `paint_focus()` is deprecated. Use `gtk_render_focus()` instead.
    * [ ] `GtkWidget.get_style()` is deprecated.
  * [ ] Gtk.Stock is deprecated.
    * [ ] Icons: [Icon migration guide](https://docs.google.com/document/d/1KCVPoYQBqMbDP11tHPpjW6uaEHrvLUmcDPqKAppCY8o/pub), [Icon replacement list](https://docs.google.com/spreadsheets/d/1HavJQRPpMuq-N0GoN1wJR-9KEGXpKy3-NEPpZZkUGJY/pub?output=html)
  * [ ] GtkImageMenuItem has been deprecated in Gtk 3.10. Get rid of its usage or build a replacement. Why do the Gtk+ people think they should remove this feature?
  * [ ] GtkAlignment is deprecated, replace by other widgets
  * [ ] GtkTable is deprecated, replace by GtkTreeView, GtkGrid or GtkListBox
  * [x] `GtkH*`/`GtkV*`:
    * [x] GtkHBox, GtkVBox → GtkBox
    * [x] GtkHButtonBox, GtkVButtonBox → GtkButtonBox
    * [x] GtkHSeparator, GtkVSeparator → GtkSeparator
    * [x] GtkHScale, GtkVScale → GtkScale
    * [x] GtkHPaned, GtkVPaned → GtkPaned
  * [x] GtkComboBoxEntry
  * [ ] Code: deprecation Gtk.Alignment's xalign, yalign, xpad, ypad (not everywhere). Make sure glade isn't adding those again. Use Glade 3.19.x or newer.
    * [x] xpad, ypad
    * [ ] xalign, yalign
* [ ] clean up code
  * [ ] marginalize usage of numeric constants instead of their enum (see [#156](https://github.com/exaile/exaile/issues/156#issuecomment-149591165)).
  * [ ] try replacing the `button-press` event by `popup` event where possible (see [#156](https://github.com/exaile/exaile/issues/156#issuecomment-149591165)).
* [ ] port to GtkApplication
  * [ ] Plugin inhibitsuspend doesn't need to do fancy dbus stuff any more but can rely on Gtk.Application.inhibit()
* [ ] Move to using GtkTemplate. Possibly move some code to glade (GtkBuilder) .ui files. See [use-gtktemplate](https://github.com/genodeftest/exaile/tree/use-gtktemplate)
  Looks like this cannot be done with current state of Gi, see [virtuald/pygi-composite-templates#5](https://github.com/virtuald/pygi-composite-templates/issues/5).

Notes:
To mark deprecations, this could be helpful: https://wiki.python.org/moin/PythonDecoratorLibrary#Generating_Deprecation_Warnings

An older version of this list is in exaile/FUTURE and should probably be updated…

# useful tools
* [sysprof](https://wiki.gnome.org/Apps/Sysprof) (note the 3.20 update), [git](https://git.gnome.org/browse/sysprof/)

# useful documentation
* [Designing APIs for multiple languages](https://blogs.gnome.org/chergert/2016/04/18/designing-apis-for-multiple-languages/) focuses on C <-> python interaction