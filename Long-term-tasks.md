This page lists some long-term tasks which should probably be done after GI/Gtk3 migration:
* [ ] get rid of everything deprecated in Gtk 3.x to prepare for Gtk 4. There will be API changes (deprecations, breaks?) because parts of Exaile's API e.g. base on GtkStock, which is deprecated.
* [ ] migrate to Python 3
* [ ] redesign preferences page, see [#106](https://github.com/exaile/exaile/pull/106#issuecomment-112257254) and [#117](https://github.com/exaile/exaile/issues/117#issuecomment-114544119) for reasons why.
* [ ] update test or get rid of them, they are outdated

Notes:
To mark deprecations, this could be helpful: https://wiki.python.org/moin/PythonDecoratorLibrary#Generating_Deprecation_Warnings

An older version of this list is in exaile/FUTURE and should probably be updated…