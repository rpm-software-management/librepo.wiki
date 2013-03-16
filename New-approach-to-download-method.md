- Why? Because the blocking during download is bad!
- How to solve it? Use internally only nonblocking curl multi handle.

* [ *This page probably doesn't contain any useful info for almost everyone except me* ]
* [ All codes are more or less C pseudo code - do not expect its functionality and syntactic validity! ]
* [ Object in context of this document is in fact a simple structure (which may or may not have a associated functions). It is because some structures in librepo have a associated functions so it is more natural (at least for me) call them objects. ]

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

- Each repo module (yum, rpm, ..) implements its own Finite State Machine (lets call them RMFSM - Repo Module Finite State Machine).
- All those RMFSM have a common interface and enum of states they can report to control function on higher level (implemented by lr_handle_perform function). This control function itself is FMS (lets call it TFSM - Top Finite State Machine).
- Main time consuming operations (**downloading and checksum calculation**) will be done outside of repo modules (out of RMFSM)! <- This should simplify repo modules implementation.
- This operations with high time consumption will be done by TFSM itself (So there will be only one common download and checksum (non blocking) implementation for all modules).
- There is need to implement non bocking downloading and checksum calculation.

### Pseudo code of lr_handle_perform (control function (TFSM) on the top level):

    int lr_handle_perform(handle, result) {
      // LOOP
      // Check the state of TFSM - Are there any downloads or checksums to do?
      // If yes:
      //  - download or calculate checksum in non blocking way
      //    and continuously (based on LRO_PERFORMTIMEOUT)
      //    return control to the higher level.
      // If not: pass control to the RMFSM
      //  - Act upon the results from RMFS
      //   - Set internal state to download files/compute checksum
      //   - RMFS return LRE_OK - All done - Break loop
      //   - RMFS return LRE_* - Error - Break loop - report error to the higher level
      // LOOP END
    }

### [Draft] of TFSM - possible interface and datatypes:

The `lr_FsmData` object will be stored in `lr_Handle`.
- It will be created by first call of `lr_handle_perform`
- Destroyed after a final call - the call returning success or error code.

**Content of the lr_FsmData object:**
- State of TFSM
- Download data (data associated with ongoing downloading)
 - Used curl multihandle, all used curl easyhandles, opened files, mirrorlist, etc..
- Checksum data (data associated with ongoing checksum calculations)
 - List of files to process, processed files and its results, etc...
- Repo Module FST data (state data for the RMFSM)
 - void pointer for data used by RMFSM
- Task object (object used for data exchange between TFSM and RMFSM)
 - RMFSM could "signalize" requests for TFSM ("Hey TFSM! I need to download this few files. Do your best!", "Hey TFSM! It's me again! I need to calculate checksum for this files.", ...)
 - TFSM pass results of the requests through this object to the RMFSM.

**lr_TfsmTask**
- This object serves as mediator for setting tasks to the TFSM from an RMFSM.
- When RMFSM sets a task and return control to TFSM, the TFSM will do the task and call RMFSM again after the task is complete. So there is guaranteed that RMFSM will have available results on the next invocation.

lr_TfsmTask:

    typedef enum {
      LR_TFSM_TASK_DOWNLOAD,
      LR_TFSM_TASK_CHECKSUM,
    } lr_TfsmTaskType;

    typedef struct {
      lr_TfsmTaskType type;
      void *ctx;
    } _lr_TfsmTask;
    typedef _lr_TfsmTask * lr_TfsmTask;
    
    // Private functions
    void lr_tfsmtask_new(lr_TfsmTask task, lr_TfsmTaskType type, void *ctx);
    void lr_tfsmtask_clear(lr_TfsmTask task);
    // Public functions
    void lr_tfsmtask_new_download(lr_TfsmTask task, lr_DownloadCtx *ctx);
    void lr_tfsmtask_new_checksum(lr_TfsmTask task, lr_ChecksumCtx *ctx);

lr_TfsmData:

    typedef enum {
      LR_TFSM_START,
      LR_TFSM_ERROR,
      LR_TFSM_MODULE,
      LR_TFSM_DOWNLOAD,
      LR_TFSM_CHECKSUM,
      LR_TFSM_DONE,
    } lr_TfsmState;
    
    typedef struct {
      lr_TfsmState state;
      lr_DownloadCtx download_ctx;
      lr_ChecksumCtx checksum_ctx;
      lr_TfsmTask tfsm_task; 
      void * rmfsm_data;
    } _lr_TfsmData;
    typedef _lr_TfsmData * lr_TfsmData;

### [Draft] of Checksumming FSM (CSFSM) - possible interface and datatypes:

- All current checksumming functions stay untouched. 
- But there is need to have a non blocking checksumming function (a repodata could have a files with sizes >100M so calculating checksum could be a pretty time consuming operation).
- lr_checksum_perform(lr_ChecksumCtx ctx) could return LRE_BADARG, LRE_INPROGRESS and LRE_DONE.

Draft:

    // Input lr_List item
    typedef struct {
      int fd;
      char *path;
      lr_ChecksumType type;
    } _lr_ChecksumTarget;
    typedef _lr_ChecksumTarget * lr_ChecksumTarget;

    // Output lr_List item
    typedef struct {
      int fd;
      char *path;
      lr_ChecksumType type;
      char *checksum;
      lr_Error err;  // Encountered error or NULL if no error
    } _lr_ChecksumResult;
    typedef _lr_ChecksumResult * lr_ChecksumResult;

    typedef struct {
      lr_List waiting;   // List of lr_ChecksumTargets
      lr_List finished;  // List of lr_ChecksumResults
      // Current unfinished checksum
      EVP_MD_CTX *ctx;  /*!< Context */
      int fd;           /*!< Processed fd */
    } _lr_ChecksumCtx;
    typedef _lr_ChecksumCtx * lr_ChecksumCtx;

    lr_ChecksumCtx lr_checksum_ctx_new();
    void lr_checksum_ctx_free(lr_ChecksumCtx ctx);
    void lr_checksum_ctx_add_fn(lr_ChecksumCtx ctx, const char *filename, lr_ChecksumType type);
    void lr_checksum_ctx_add_fd(lr_ChecksumCtx ctx, int fd, lr_ChecksumType type);
    int lr_checksum_perform(lr_ChecksumCtx ctx);
    lr_List lr_checksum_ctx_results(lr_ChecksumCtx ctx);  // Return reference to list of lr_ChecksumResults

## More pseudo codes (only draft!!)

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
    } lr_PerformFsmData;

New attributes in lr_Handle:
* status of download `lr_DownloadStatus`
* download data `lr_Download`

## TODO (after this big rewrite)
- Rename lr_CurlTargetList -> lr_DownloadTargets
- Replace other internal lists by lr_List
- Add some new options to the lr_ChecksumContext
 - Timeout option (to avoid too many quick returns on high performance computers)