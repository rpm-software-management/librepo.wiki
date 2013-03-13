- Why? Because the blocking during download is bad!
- How to solve it? Use internally only nonblocking curl multi handle.

*[This page probably doesn't contain any useful info for almost everyone except me]*

## Usage
* Interruptible librepo Python bindings
* Easy interruptible downloading in programs using librepo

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


