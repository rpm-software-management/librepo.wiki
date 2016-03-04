### librepo/handle.h

* Add LRO_FOO element into LrHandleOption
* Add LRI_FOO element into LrHandleInfoOption.
* Note! Don't use underscores into option name!
* If needed, define constant LRO_FOO_DEFAULT with default value for the option
and LRO_FOO_MIN and LRO_FOO_MAX that will keep max and min values for
the option.

### librepo/handle_internal.h

* Add "foo" member into struct _LrHandle.

### librepo/handle.c

* In lr_handle_init() add initialization of the "foo" member into its default
value.
* In lr_get_curl_handle() set the default value into curl handle if needed.
* If the "foo" member is allocated, free it in lr_handle_free().
* In lr_handle_setopt() add case statement for the LRO_FOO.
* In lr_handle_getinfo() add case statement for LRI_FOO.

### librepo/python/librepomodule.c

* In init_librepo() add both LRO_FOO and LRI_FOO.

### librepo/python/handle-py.c

* In py_setopt() add support for LRO_FOO.
* In py_getinfo() add support for LRI_FOO.

### librepo/python/__init__.py

* Update module doc string
** Add doc for LRO_FOO and LRI_FOO.

### tests/python/tests/test_handle.py

* Test set/read of the new option + test default value (by use of None).