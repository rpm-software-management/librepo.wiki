Starting today (8.7.2013), Librepo is being migrated to the [GLib2 library](https://developer.gnome.org/glib).

Why?
* GLib2 library is already widely used in most Linux systems and it is almost crucial part of a lot of distros.
* GLib2 provides a lot of useful stuff which could make code of the Librepo clearer and easiest to maintain.
* GLib2 implements a lot of stuff that Librepo already implements by itself in misc module. So with glib, we could throw away a lot of stuff from this module and be more focused on what really matters (repository manipulation).
* GLib2 is pretty lightweight in Fedora, it has only five immediate dependencies (http://tmlcoch.fedorapeople.org/glib2.png)
