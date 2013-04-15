## New internal mirrorlist

* **Provide support for deleting mirrors**
* **Keep track of individual parts of main internal mirrorlist** - In current state, when user change LRO_MIRRORLIST or LRO_URL, main internal mirror list is regenerated. When user have a mirrorlist with some items deleted, after regeneration these items would show up again.

Solution:
* Keep internal representation of mirrorlist separeted from the main internal mirrorlist. When user change LRO_MIRRORLIST, regenerate its internal representation and then regenerate main mirrorlist. If user change only LRO_URL, regenerate main mirrorlist only. Main mirrorlist (re)generation = LRO_URL + internal mirrorlist.
* LRI_MIRRORS - presents only content of mirrorlist and not the content of main internal mirrorlist.
* Mirrorlist of local repositories will be loaded automatically. But to the internal mirrorlist it would be included only if the LRO_MIRRORLIST will used!

### New public python interface of the mirrorlist:

    h.mirrors - getter - Internal  (without LRO_URL)
    h.mirrors - setter - [ url1, url2, ... ]

## New callback with info about single downloads

### 1st solution

Add new callback, which will be called for each single downloaded file.

    int (user_data, url, total_to_download, downloaded);

### 2nd solution

Use almost the same approach as is current.

    int (user_data, total_to_download, downloaded, list_of_transfers);

Item in list of transfers will contain a tuple with:
* URL
* Size of file
* Downloaded size
* (?) Remote filename of downloaded file
* (?) Average download speed
* (?) Elapsed time

## New list of targets to download (new lr_CurlTargetList):

* URL (relative or absolute)
* File descriptor (fd) where a content will be written to
* Offset where to start downloading (-1 determine from fd, 0 download all from scratch, x start download since x-th byte)
* Checksum value
* Checksum type

Except the URL and the fd all other items are optional.