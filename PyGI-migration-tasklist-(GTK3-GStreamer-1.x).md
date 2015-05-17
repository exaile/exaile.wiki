Bug report that started this all: https://github.com/exaile/exaile/issues/3

Stuff @sjohannes is doing:
* [x] UI launches now via pygtkcompat

Stuff @virtuald is doing:
* [ ] Migrating GtkBuilder/glade files to GTK 3.x
* [ ] Fixing various preferences dialog bugs
* [ ] Implementing GTK template thing that @mathbr mentioned to simplify composite widget development

Stuff nobody is doing yet:
* [ ] Look at the [patch](https://github.com/thiblahute/exaile/commit/d6e0a1587b3329c0dcdb5d5a0ae8f71fa51bf149) from @thiblahute to see if it has useful fixes
* [ ] Get some audio working on Linux (unified works for sjohannes)
* [ ] Get some audio working on Windows
* [ ] Rewrite the audio system (keeping only one engine)?
* [ ] Ensure that audio outputs can still be switched on the fly
* [ ] Make sure that multiple audio outputs still work (Preview device)
* [ ] Fix Windows installer to use the [all-in-one installer](http://sourceforge.net/projects/pygobjectwin32/files/)

Bugs we're aware of:
* segfault on Linux when using the `View -> Columns` menu item
