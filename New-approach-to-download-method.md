- Why? Because the blocking during download is bad!
- How to solve it? Use internally only nonblocking curl multi handle.

*[This page probably doesn't contain any useful info for almost everyone except me]*

## Usage
* Interruptible librepo Python bindings
* Easy interruptible downloading in programs using librepo

## Brainstorming
Unify approach to downloading.. Only one internal nonblocking download function:

    // downloading is blocking until complete or error
    handle.setopt(LRO_PERFORMTIMEOUT, -1); // default value
    // return circa every 1000ms 
    handle.setopt(LRO_PERFORMTIMEOUT, 1000); // probably ms
    do {
      rc = handle.perform(res)
      if (stop_flag)
        rc = handle.break(res);
    } while (rc == LRE_DOWNLOADING);


