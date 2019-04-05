# Dependencies on other python packages
Except for [cddb](https://github.com/exaile/exaile/wiki/Python3-dependencies-migration-tasklist#cd-info) and spydaap, every piece of software required by Exaile is available for Python 3. This page is thus archived. See [#246](https://github.com/exaile/exaile/issues/246) instead.

This file was created as a clone of the DEPS file

## Essential:
* [x] python (== 2.7.x)
	* python3 of course
* [x] gtk+ >= 3.10
	* preferred: gtk+ >=3.20.4, not only because of [#257](https://github.com/exaile/exaile/issues/257)
	* through pygobject
* [x] gstreamer >= 1.4
	* through pygobject
* [x] gstreamer-plugins-good >= 1.4
	* through pygobject
* [x] mutagen (>= 1.10)
	* package supports both python2 and python3
	* see https://bitbucket.org/lazka/mutagen/overview
* [x] dbus-python
	* package supports both python2 and python3
	* see https://wiki.freedesktop.org/www/Software/DBusBindings/#dbus-python
* [x] pygobject (>= 3.13.2)
	* package supports both python2 and python3
	* see https://wiki.gnome.org/Projects/PyGObject
* [x] python-cairo
	* package supports both python2 and python3
	* see http://cairographics.org/pycairo/
* GIR libraries for GTK+/GStreamer
	* not applicable: no python libraries

## Translation:

* [x] gettext
	* included in python3 standard library

## Documentation:

* [x] sphinx
	* package supports both python2 and python3
	* see https://pypi.python.org/pypi/Sphinx/1.3.4
* help2man
	* not applicable: binary file

## Device detection (one of the following):

* hal
	* deprecated and replaced by udisks(2)
* udisks
	* deprecated and replaced by udisks2
* [x] udisks2
	* through pygobject

## Scalable icons:

* [x] librsvg2
	* through pygobject
	* not directly used (only through Gtk+ API)

## Plugins from DEPS file

### CD info:

* [ ] python-cddb
	* not yet ported to python3
	* hasn't seen an update in 12 years. Still seems to work (2019-04-05).

### DAAP server and DAAP client:

* [ ] spydaap
	* see [egh/spydaap](https://github.com/egh/spydaap) or – in case they don't accept our patches – [exaile/spydaap](https://github.com/exaile/spydaap)

### Last.FM integration:

* [x] pylast
	* package supports both python2 and python3
	* see https://pypi.python.org/pypi/pylast

### Musicbrainz covers:

* [x] musicbrainzngs
	* package supports both python2 and python3
	* build and shipped for both python2 and python3 on Debian, Fedora and Arch

### Podcast plugin:

* [x] feedparser
	* package supports both python2 and python3
	* see https://pypi.python.org/pypi/feedparser/5.2.1

## More dependencies not yet listed in DEPS file
Not yet in DEPS file, but in PLUGININFO files:

### IPython console: 

* [x] IPython
	* package supports both python2 and python3
	* see https://ipython.org/

### Keybinder

* [x] Keybinder3
	* through pygobject

### lyricwiki

* [x] Beautifulsoup
	* Exaile needs to be ported to beautifulsoup4
		* this can be ahead of the switch to python3 since package supports both versions
		* see http://www.crummy.com/software/BeautifulSoup/

### wikipedia

* [x] WebKit2Gtk4 (Gtk+ 3.x WebKit 2)
	* through pygobject

### lyricsmania

* [x] lxml
	* package supports both python2 and python3
	* see https://pypi.python.org/pypi/lxml/3.5.0

### Notifyosd, notify:

* [x] libnotify
	* through pygobject

### winmmkeys

* ~~[x] pyHook~~
	* ~~status unclear, no recent update available~~
        * has been replaced by "keyboard"
* [x] keyboard
        * Supports Python 2 and 3.