- Why?
 - Because the blocking during download is bad! - E.g. Python bindings are not interruptible, no way to abort lr_handle_perform() gracefully, ...
- How to solve it?
 - Transform the lr_handle_perform() function to the Finite State Machine.
 - Transform Yum module (specifically lr_yum_perform function) to the Finite State Machine.
 - Transform downloading function to the Finite State Machine and use nonblocking curl multi handle.
 - Transform checksum calculation to the Finite State Machine.
 - Interconnect this bunch of FSMs to the single (hopefully operational) unit.

## Notes:
* [ *This page probably doesn't contain any useful info for almost everyone except me* ]
* [ All codes are more or less C pseudo code - do not expect its functionality and syntactic validity! ]
* [ Term "object" (in context of this document) refers to a struct with associated functions. ]

## Goals
* Interruptible librepo Python bindings.
* Simple and interruptible downloading in programs using librepo.
* Achieve all of this without threading or multiprocessing.

## Main idea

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

## Implementation

- Each repo module (yum, rpm, ..) implements its own Finite State Machine (lets call them RMFSM - Repo Module Finite State Machine).
- All those RMFSM have a common interface and enum of states they can report to control function on higher level (implemented by lr_handle_perform function). This control function itself is FMS (lets call it TFSM - Top Finite State Machine).
- Main time consuming operations (**downloading and checksum calculation**) will be done outside of repo modules (out of RMFSM but!! this is not a mandatory - for a small file it's perfectly fine do the checksum in the blocking way in RMFSM).
- This operations with high time consumption will be done by TFSM itself.

### Pseudo code of lr_handle_perform (control function (TFSM) on the top level):

    int lr_handle_perform(handle, result) {
      int ret = LRE_DONE;
      while (1) {
      // Check the state of TFSM - Are there any downloads or checksums to do?
      // If yes:
      //  - do one step of download or checksum calculation
      // If not:
      //  -pass control to the RMFSM
      //   - RMFS return LRE_INPROGRESS and task is set - prepare to checksum calculation or downloading on the next invocation
      //   - RMFS return LRE_INPROGRESS - just continue
      //   - RMFS return LRE_DONE - All done - Break loop
      //   - RMFS return LRE_ERROR - Error - Break loop - ret = LRE_ERROR;
      // return LRE_INPGORESS; (frequency is based on the value of the LRO_PERFORMTIMEOUT option)
      }
      return ret;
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
      lr_ChecksumTarget *target;  /*!< Pointer to waiting list */
      EVP_MD_CTX *ctx;            /*!< Context */
      int fd;                     /*!< Processed fd */
    } _lr_ChecksumCtx;
    typedef _lr_ChecksumCtx * lr_ChecksumCtx;

    lr_ChecksumCtx lr_checksum_ctx_new();
    void lr_checksum_ctx_free(lr_ChecksumCtx ctx);
    void lr_checksum_ctx_add_fn(lr_ChecksumCtx ctx, const char *filename, lr_ChecksumType type);
    void lr_checksum_ctx_add_fd(lr_ChecksumCtx ctx, int fd, lr_ChecksumType type);
    int lr_checksum_perform(lr_ChecksumCtx ctx);
    lr_List lr_checksum_ctx_results(lr_ChecksumCtx ctx);  // Return reference to list of lr_ChecksumResults

### [Draft] of Downloading FSM (DFSM) - possible interface and datatypes:

Draft:

    // Input lr_List item
    typedef struct {
      // Attributes set by user
      int fd;                  /*!< Opened fd where data will be written to */
      char *url;               /*!< Relative URL */
      char *baseurl;           /*!< Instead of mirror use this baseurl */
      lr_ChecksumType type;    /*!< Checksum type */
      char *checksum;          /*!< Expected checksum */
      // Internal attributes
      int downloaded;          /*!< Already downloaded? 0 - no, otherwise - yes */
      CURL *handle;            /*!< CURL easy handle */
      FILE *f;                 /*!< Opened file handle from fd */
      lr_CbData cb_data;       /*!< Handle callback data */
    } _lr_DownloadTarget;
    typedef _lr_DownloadTarget * lr_DownloadTarget;

    // Output lr_List item
    typedef struct {
      int fd;
      char *url;
      char *complete_url;  /*!< Full URL where file was downloaded */
      lr_Error err;        /*!< Encountered error or NULL if no error */
    } _lr_DownloadResult;
    typedef _lr_DownloadResult * lr_DownloadResult;

    typedef struct {
      lr_List waiting;   // List of lr_DownloadTargets
      lr_List finished;  // List of lr_DownloadResults
      // Current unfinished download
      lr_InternalMIrrorlist iml;
      CURLM *handle;
      lr_SharedCbData scb_data;
    } _lr_ChecksumCtx;
    typedef _lr_ChecksumCtx * lr_ChecksumCtx;

    lr_DownloadCtx lr_download_ctx_new();
    void lr_download_ctx_free(lr_DownloadCtx ctx);
    void lr_download_ctx_add_url(lr_DownloadCtx ctx, const char *url, int fd, lr_ChecksumType type, const char *checksum);
    int lr_download_perform(lr_DownloadCtx ctx);
    lr_List lr_download_ctx_results(lr_DownloadCtx ctx);  // Return reference to list of lr_DownloadResults

## TODO (after this big rewrite)
- Rename lr_CurlTargetList -> lr_DownloadTargets
- Replace other internal lists by lr_List
- Add some new options to the lr_ChecksumContext
 - Timeout option (to avoid too many quick returns on high performance computers)