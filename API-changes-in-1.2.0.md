##

New options:

LRO_MIRRORLISTURL

## C

### LrYumRepo structure

* "mirrorlist" field is now dedicated only for path to mirrorlist file.
* Path to metalink file is stored in the new "metalink" field.

## Python

### Result.yum_repo dict

* Value under key "metalink" is now dedicated only for path to mirrorlist file.
* Path to metalink file is stored under "metalink" key.
