## Common

* Option ``LRO_MIRRORLIST`` **is deprecated**, use ``LRO_MIRRORLISTURL`` or ``LRO_METALINKURL`` instead.
* New options ``LRO_MIRRORLISTURL`` (``LRI_MIRRORLISTURL``) for set (get) a mirrorlist URL and ``LRO_METALINKURL`` (``LRI_METALINKURL``) for set (get) a metalink URL.

## C

### LrYumRepo structure (returned by ``lr_result_getinfo()`` with ``LRR_YUM_REPO`` option)

* "mirrorlist" field is now dedicated only for path to mirrorlist file.
* Path to metalink file is stored in the new "metalink" field.

## Python

### Result.yum_repo dict (returned by ``result.yum_repo``)

* Value under key "mirrorlist" is now dedicated only for path to mirrorlist file.
* Path to metalink file is stored under "metalink" key.
