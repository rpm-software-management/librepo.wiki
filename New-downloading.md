### New callback type

    int (user_data, total_to_download, downloaded, list_of_transfers);

Item in list of transfers will contain:
* URL
* (?) Remote filename of downloaded file
* Size of file
* Downloaded size
* (?) Average download speed
* (?) Elapsed time

### List of targets to download (new lr_CurlTargetList):

* URL (relative or absolute)
* File descriptor (fd) where a content will be written to
* Offset where to start downloading (-1 determine from fd, 0 download all from scratch, x start download since x-th byte)
* Checksum value
* Checksum type

Except the URL and the fd all other items are optional.

