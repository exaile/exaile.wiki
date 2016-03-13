This is a collection of tips I found useful for debugging exaile. Please expand this list if you can contribute anything.

# General
## Log file
Where can I find log files?
* on Linux:
  * `~/.cache/exaile/logs/`, old files have a .1, .2, … name suffix
  * `~/.local/share/exaile/logs/` for Exaile 3.x releases
* TODO: Windows, Mac OS

## Command line options
Looking at `exaile --help` reveals:
* `--debug`
* `--eventdebug`
* `--eventdebug-full`
* `--threaddebug`

# Using a debugger: GDB
1. run `gdb python2` or `gdb python3`
2. inside gdb, `(gdb) run exaile --startgui`
Refer to the [Python Documentation](https://wiki.python.org/moin/DebuggingWithGdb)
Especially useful here:
* `(gdb) py-bt` supplementing `(gdb) bt`
* `(gdb) info threads`. Note that [python itself is single-threaded](https://docs.python.org/3/glossary.html#term-global-interpreter-lock) unless you are using `concurrent.futures.ProcessPoolExecutor` or some similiar stuff.

# Tips for debugging issues related to Gtk+ or GLib
Look at documentation for [Gtk+](https://developer.gnome.org/gtk3/stable/gtk-running.html) and [GLib](https://developer.gnome.org/glib/stable/glib-running.html). This e.g. reveals a practical way to get rid of `Gtk-WARNING`s:

## Enable diagnostic warnings on Fedora
On Fedora stable you might want to set the `G_ENABLE_DIAGNOSTIC` environment variable to test this since Glib warnings are disabled by default on Fedora. See [this commit](http://pkgs.fedoraproject.org/cgit/glib2.git/commit/?h=f22&id=bdab866334343601ca6b92e23029b4bd78ca6de6).

## Eliminating `Gtk-WARNING`s

1. run gdb with `G_DEBUG=fatal-warnings gdb python2`
2. run exaile from gdb with `run exaile --startgui`
3. do whatever causes `Gtk-WARNING`. This will lead to a crash in exaile.
4. debug this crash with gdb

___WARNING:___ This will freeze your X server if the crash happens in a menu. This is due to [X grabbing all input on open menus](https://tronche.com/gui/x/xlib/input/pointer-grabbing.html). When gdb stops exaile inside a menu it can't leave the input grab.

### Prevent X server from freezing your Desktop when debugging exaile
I recommend starting exaile on another X server or on a Wayland backend. Workaround:
run exaile on a nested X server inside weston:

1. install weston
2. run `weston --modules=xwayland.so` (note: from now on all your Gtk+ 3.x applications will try to start inside weston due to preferring Wayland over X)
3. inside weston, run `env | grep DISPLAY` to figure out which X11 display to start exaile on
4. before running gdb, add `GDK_BACKEND=x11` and `DISPLAY=:1` (or whatever you got the step before) to its environment

To make Gtk+ 3.x applications not run inside weston but use your current X11 desktop session, run them with `GDK_BACKEND=x11` environment variable set.
