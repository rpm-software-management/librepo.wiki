## External program

Set ``LIBREPO_DEBUG`` environmental variable to a positive value and run the external program. E.g.:

    $ LIBREPO_DEBUG="1" dnf update

## Python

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

**WARNING:** When python debug log handler is used, the librepo starts to be THREAD-UNSAFE!

## C

Example of the simplest log handler:

    static void
    log_handler_cb(const gchar *log_domain G_GNUC_UNUSED,
                   GLogLevelFlags log_level G_GNUC_UNUSED,
                   const gchar *message,
                   gpointer user_data G_GNUC_UNUSED)
    {
        g_print ("%s\n", message);
    }

Setting the log handler:

    // Setup logging (optional step)

    g_log_set_handler("librepo", G_LOG_LEVEL_ERROR |
                                 G_LOG_LEVEL_CRITICAL |
                                 G_LOG_LEVEL_DEBUG |
                                 G_LOG_LEVEL_WARNING,
                      log_handler_cb, NULL);
