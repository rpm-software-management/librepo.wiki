### New internal mirrorlist

* **Provide support for deleting mirrors**
* **Keep track of individual parts of main internal mirrorlist** - In current state, when user change LRO_MIRRORLIST or LRO_URL, internal mirror list is regenerated. When user have a mirrorlist with some items deleted, after regeneration these items would show up again.

Solution:
* Keep internal representation of mirrorlist separeted from the main internal mirrorlist. When user change LRO_MIRRORLIST, delete regenerate its internal representation and then regenerate main mirrorlist. If user change only LRO_URL, regenerate main mirrorlist only. Main mirrorlist (re)generation = LRO_URL + internal mirrorlist.

### New callback type

    int (user_data, total_to_download, downloaded, list_of_transfers);

Item in list of transfers will contain:
* URL
* Size of file
* Downloaded size
* (?) Remote filename of downloaded file
* (?) Average download speed
* (?) Elapsed time

### List of targets to download (new lr_CurlTargetList):

* URL (relative or absolute)
* File descriptor (fd) where a content will be written to
* Offset where to start downloading (-1 determine from fd, 0 download all from scratch, x start download since x-th byte)
* Checksum value
* Checksum type

Except the URL and the fd all other items are optional.

