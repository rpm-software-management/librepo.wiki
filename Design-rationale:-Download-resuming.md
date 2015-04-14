Librepo tries to resume only files that were originaly downloaded by librepo and weren't downloaded completely.

How it works:

* When Librepo creates a file - mark them as downloaded by librepo
* When Librepo successfully downloads a file - remove the mark
* Allow to resume only files that are marked as downloaded by librepo
* The marking is done by extended file attributes ``xattrs``.

It's because:

* We don't want to try resume on files that are completely downloaded.
* We don't want to resume on files that weren't downloaded by librepo originaly, because it's content could be wrong.
