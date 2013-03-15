- Why? Because the blocking during download is bad!
- How to solve it? Use internally only nonblocking curl multi handle.

* [ *This page probably doesn't contain any useful info for almost everyone except me* ]
* [ All codes are more or less C pseudo code - do not expect its functionality and syntactic validity! ]

## Goals
* Interruptible librepo Python bindings.
* Simple and interruptible downloading in programs using librepo.

## Brainstorming
Unify approach to downloading.. Only one internal nonblocking download function (no more lr_curl_single_download function! - maybe the function will stay here, but only as a wrapper over new lr_multi_download - uh, the name is really ugly - maybe rename)

Example of new approach:

    // downloading is blocking until complete or error
    handle.setopt(LRO_PERFORMTIMEOUT, -1); // default value
    // in this case, all remains the same as usual
    
    // return circa every 1000ms 
    handle.setopt(LRO_PERFORMTIMEOUT, 1000); // probably ms
    // in this case, we need a loop
    do {
      rc = handle.perform(res)
      if (stop_flag)
        rc = handle.break(res);
    } while (rc == LRE_DOWNLOADING);

## Internal implementation

- Each repo module (yum, rpm, ..) implements its own Finite State Machine.
- All those FSM have a common interface and enum of states they can report to control function on higher level (implemented by lr_handle_perform function).

How to do things in non blocking way as easily as possible:
- Main time consuming operations (**downloading and checksum calculation**) will be done out of repo modules! (This should simplify module implementation.).

    int lr_handle_perform(handle, result) {
      // Check the state of internal FSM - Are there any downloads or checksums to do?
      // 
    }

    typedef enum {
      LR_DOWNLOAD_NONE;
      LR_DOWNLOAD_PREPARED;
      LR_DOWNLOAD_INPROGRESS;
      LR_DOWNLOAD_FAILED;
      LR_DOWNLOAD_SUCCESSFUL;
    } lr_DownloadStatus;

New lr_Download object:

    typedef struct {
      lr_SharedCallbackData shared_cb_data;
      lr_CallbackData cb_data[];  // Each easy_handle has its own cb_data
      lr_CurlTargetList targets;
    } lr_Download;

New attributes in lr_Handle:
* status of download `lr_DownloadStatus`
* download data `lr_Download`