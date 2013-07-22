Starting today (8.7.2013), Librepo is being migrated to the [GLib2 library](https://developer.gnome.org/glib).

Why?
* GLib2 library is already widely used in most Linux systems and it is almost crucial part of a lot of distros.
* GLib2 provides a lot of useful stuff which could make code of the Librepo clearer and easiest to maintain.
* GLib2 implements a lot of stuff that Librepo already implements by itself in misc module. So with glib, we could throw away a lot of stuff from this module and be more focused on what really matters (repository manipulation).
* GLib2 is pretty lightweight in Fedora, it has only five immediate dependencies (http://tmlcoch.fedorapeople.org/glib2.png)

## C API changes

Notes:
* Most of API changes are just a new function parameter ``GError **`` for detailed error reporting.
 * If you don't want to use this reporting now, you could just pass NULL.
 * If you want to see an example, how to use the new error reporting, look at the [createrepo_c wiki](https://github.com/Tojaj/createrepo_c/wiki/Createrepo_c-Error-Reporting#example-of-usage).
 * More info about GLib2 style error reporting look at the [GLib2 documentation](https://developer.gnome.org/glib/2.34/glib-Error-Reporting.html).

### checksum.h

Removed obsolete ``CHECKSUM_MD2``

From:

    char *lr_checksum_fd(lr_ChecksumType type, int fd);
    int lr_checksum_fd_cmp(lr_ChecksumType type,
                           int fd,
                           const char *expected,
                           int caching);

To:

    char *lr_checksum_fd(lr_ChecksumType type, int fd, GError **err);
    int lr_checksum_fd_cmp(lr_ChecksumType type,
                           int fd,
                           const char *expected,
                           int caching,
                           GError **err);

New ``lr_checksum_fd_cmp`` return values:
* ``-1`` Error encountered
* ``0`` Checksums match
* ``1`` Checksums are different

### gpg.h

Each function received a new ``GError **`` param.

### handle.h

``lr_handle_perform()`` gets ``GError **`` parameter. New prototype looks like:

    int lr_handle_perform(lr_Handle handle, lr_Result result, GError **err);

These function was removed:

    int lr_handle_last_curl_error(lr_Handle handle);
    int lr_handle_last_curlm_error(lr_Handle handle);
    long lr_handle_last_bad_status_code(lr_Handle handle);
    const char *lr_handle_last_curl_strerror(lr_Handle handle);
    const char *lr_handle_last_curlm_strerror(lr_Handle handle);

This constants was removed:

    LRI_LASTCURLERR,            /*!< (long *) */
    LRI_LASTCURLMERR,           /*!< (long *) */
    LRI_LASTCURLSTRERR,         /*!< (char **) */
    LRI_LASTCURLMSTRERR,        /*!< (char **) */
    LRI_LASTBADSTATUSCODE,      /*!< (long *) */

All detailed error messages/codes/states are now reported via the ``err`` param of the ``lr_handle_perform``

## Python API changes

### Removed constants:

    CHECKSUM_MD2

    LRI_LASTCURLERR
    LRI_LASTCURLMERR
    LRI_LASTCURLSTRERR
    LRI_LASTCURLMSTRERR
    LRI_LASTBADSTATUSCODE

### NEW - Debug handler:

Example of usage:

    import librepo

    def debug_function(msg, userdata):
        userdata["counter"] += 1
        print msg

    user_data = { 'counter': 0 }
    librepo.set_debug_log_handler(debug_function, user_data)

Note: the user_data param is optional and could be omitted:

    import librepo

    def debug_function(msg, _):
        print msg

    librepo.set_debug_log_handler(debug_function)

## TODO:

* Add support for GError ** to the other librepo modules
* More detailed Python exception messages (based on GErrors)