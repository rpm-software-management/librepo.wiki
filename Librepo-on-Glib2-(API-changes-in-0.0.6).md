Starting today (8.7.2013), Librepo is being migrated to the [GLib2 library](https://developer.gnome.org/glib).

**Why?**
* GLib2 library is already widely used in most Linux systems and it is almost crucial part in big number of distros.
* GLib2 provides a lot of useful stuff which could make code of the Librepo clearer and thus easiest to maintain.
* GLib2 implements a lot of stuff that Librepo have to implements by itself in util module. So with glib, we could throw away a lot of stuff from util module and be more focused on things that really matters.
* GLib2 is pretty lightweight in Fedora, it has only five immediate dependencies ([Dependency graph in Fedora 17](http://tmlcoch.fedorapeople.org/glib2.png))

## C API changes

**Notes:**
* Most of the API changes are just a new function parameters ``GError **`` for detailed error reporting.
 * If you don't want to use this reporting - just pass NULL.
 * If you want to see an example, how to use the new error reporting, look at the [createrepo_c wiki](https://github.com/Tojaj/createrepo_c/wiki/Createrepo_c-Error-Reporting#example-of-usage).
 * More info about GLib2 style error reporting look at the [GLib2 documentation](https://developer.gnome.org/glib/2.34/glib-Error-Reporting.html).

### checksum.h

Removed support for obsolete MD2 checksum - Removed ``CHECKSUM_MD2`` constant

Function prototypes changed from:

    char *lr_checksum_fd(lr_ChecksumType type, int fd);
    int lr_checksum_fd_cmp(lr_ChecksumType type,
                           int fd,
                           const char *expected,
                           int caching);

To:

    char *lr_checksum_fd(lr_ChecksumType type, int fd, GError **err);
    int lr_checksum_fd_cmp(lr_ChecksumType type,
                           int fd,
                           const char *expected,
                           int caching,
                           GError **err);

``lr_checksum_fd_cmp`` return values are changed to:
* ``-1`` Error encountered
* ``0`` Checksums match
* ``1`` Checksums are different

### gpg.h

Each function received a new ``GError **`` param.

### handle.h

This types are structures (instead of pointers to structures) since now:

* ``lr_Handle`` (instead of type ``struct _lr_Handle``)

``lr_handle_perform()`` gets ``GError **`` parameter. New prototype looks like:

    int lr_handle_perform(lr_Handle handle, lr_Result result, GError **err);


Function prototypes changed from:

    lr_Handle lr_handle_init();
    void lr_handle_free(lr_Handle handle);
    int lr_handle_setopt(lr_Handle handle, lr_HandleOption option, ...);
    int lr_handle_getinfo(lr_Handle handle, lr_HandleOption option, ...);
    int lr_handle_perform(lr_Handle handle, lr_Result *result, GError **err);

To:

    lr_Handle *lr_handle_init();
    void lr_handle_free(lr_Handle *handle);
    int lr_handle_setopt(lr_Handle *handle, lr_HandleOption option, ...);
    int lr_handle_getinfo(lr_Handle *handle, lr_HandleOption option, ...);
    int lr_handle_perform(lr_Handle *handle, lr_Result *result, GError **err);

These function was removed:

    int lr_handle_last_curl_error(lr_Handle handle);
    int lr_handle_last_curlm_error(lr_Handle handle);
    long lr_handle_last_bad_status_code(lr_Handle handle);
    const char *lr_handle_last_curl_strerror(lr_Handle handle);
    const char *lr_handle_last_curlm_strerror(lr_Handle handle);

This constants was removed:

    LRI_LASTCURLERR,            /*!< (long *) */
    LRI_LASTCURLMERR,           /*!< (long *) */
    LRI_LASTCURLSTRERR,         /*!< (char **) */
    LRI_LASTCURLMSTRERR,        /*!< (char **) */
    LRI_LASTBADSTATUSCODE,      /*!< (long *) */

All detailed error messages/codes/states are now reported via the ``err`` param of the ``lr_handle_perform``

**Changed return values for LRI_* options that return a NULL-terminated array of strings.**

In previous librepo versions LRI_YUMDLIST and LRI_YUMBLIST return value shouldn't be modified and LRI_MIRRORS should be free only returned array and not a items.
I find this behavior confusing, so I changed it. Now All LRI* options (the mentioned: LRI_YUMDLIST, LRI_YUMBLIST and LRI_MIRRORS) still returns a NULL-terminated array of strings, this array is completely allocated! So the returned value have to be freed completely (each string and whole array). You could use a librepo ``g_strfreev()``.


### metalink.h

This types are structures (instead of pointers to structures) since now:

* ``lr_MetalinkHash`` (instead of type ``struct _lr_MetalinkHash``)
* ``lr_MetalinkUrl`` (instead of type ``struct _lr_MetalinkUrl``)
* ``lr_Metalink`` (instead of type ``struct _lr_Metalink``)

Changed type:

    struct _lr_Metalink {
        char *filename; /*!< Filename */
        long timestamp; /*!< File timestamp */
        long size; /*!< File size */
        lr_MetalinkHash *hashes; /*!< File checksum list (could be NULL) */
        lr_MetalinkUrl *urls; /*!< Mirrors url list (could be NULL) */
    
        int noh; /*!< Number of hashes */
        int nou; /*!< Number of urls */
        int loh; /*!< Length of hashes list (allocated len) */
        int lou; /*!< Length urls list (allocated len) */
    };

To:

    typedef struct {
        char *filename; /*!< Filename */
        long timestamp; /*!< File timestamp */
        long size;      /*!< File size */
        GSList *hashes; /*!< List of pointers to lr_MetalinkHashes (could be NULL) */
        GSList *urls;   /*!< List of pointers to lr_MetalinkUrls (could be NULL) */
    } lr_Metalink;

Function prototypes changed from:

    lr_Metalink lr_metalink_init();
    int lr_metalink_parse_file(lr_Metalink metalink, int fd, const char *filename);
    void lr_metalink_free(lr_Metalink metalink);

To:

    lr_Metalink *lr_metalink_init();
    int lr_metalink_parse_file(lr_Metalink *metalink,
                               int fd,
                               const char *filename,
                               GError **err);
    void lr_metalink_free(lr_Metalink *metalink);


### mirorlist.h

This types are structures (instead of pointers to structures) since now:

* ``lr_Mirrorlist`` (instead of type ``struct _lr_Mirrorlist``)

Changed type:

    struct _lr_Mirrorlist {
        char **urls;    /*!< List of URLs, could be NULL */
        int nou;        /*!< Number of urls */
        int lou;        /*!< Lenght of urls list (items allocated) */
    };

To:

    typedef struct {
        GSList *urls;    /*!< List URLs (char *), could be NULL */
    } lr_Mirrorlist;

Function prototypes changed from:

    lr_Mirrorlist lr_mirrorlist_init();
    int lr_mirrorlist_parse_file(lr_Mirrorlist mirrorlist, int fd);
    void lr_mirrorlist_free(lr_Mirrorlist mirrorlist);

To:

    lr_Mirrorlist *lr_mirrorlist_init();
    int lr_mirrorlist_parse_file(lr_Mirrorlist *mirrorlist, int fd, GError **err);
    void lr_mirrorlist_free(lr_Mirrorlist *mirrorlist);

### repomd.h

This types are structures (instead of pointers to structures) since now:

* ``lr_YumDistroTag`` (instead of type ``struct _lr_YumDistroTag``)
* ``lr_YumRepoMdRecord`` (instead of type ``struct _lr_YumRepoMdRecord``)
* ``lr_YumRepoMd`` (instead of type ``struct _lr_YumRepoMd``)

Changed types:

    typedef struct {
        char *cpeid;    /*!< Tag cpeid value or NULL. */
        char *value;    /*!< Tag value. */
    } lr_YumDistroTag;

    struct _lr_YumRepoMdRecord {
        char *type;                 /*!< Type of record (e.g. "primary") */
        char *location_href;        /*!< Location href attribute */
        char *location_base;        /*!< Location base attribute */
        char *checksum;             /*!< Checksum value */
        char *checksum_type;        /*!< Type of checksum */
        char *checksum_open;        /*!< Checksum of uncompressed file */
        char *checksum_open_type;   /*!< Type of checksum of uncompressed file */
        long timestamp;             /*!< File timestamp */
        long size;                  /*!< File size */
        long size_open;             /*!< Size of uncompressed file */
        int db_version;             /*!< Version of database */
    };

    struct _lr_YumRepoMd {
        char *revision; /*!< Revision string*/
        char **repo_tags; /*!< List of repo tags */
        lr_YumDistroTag *distro_tags; /*!< List of distro tags */
        char **content_tags; /*!< List of content tags */
        lr_YumRepoMdRecord *records; /*!< List of repomd records */
    
        int nort; /*!< Number of repo tags */
        int nodt; /*!< Number of distro tags */
        int noct; /*!< Number of content tags */
        int nor; /*!< Number of records */
    };

To:

    typedef struct {
        char *cpeid;    /*!< Tag cpeid value or NULL. */
        char *tag;      /*!< Tag value. */
    } lr_YumDistroTag;

    typedef struct {
        char *type;                 /*!< Type of record (e.g. "primary") */
        char *location_href;        /*!< Location href attribute */
        char *location_base;        /*!< Location base attribute */
        char *checksum;             /*!< Checksum value */
        char *checksum_type;        /*!< Type of checksum */
        char *checksum_open;        /*!< Checksum of uncompressed file */
        char *checksum_open_type;   /*!< Type of checksum of uncompressed file */
        gint64 timestamp;           /*!< File timestamp */
        gint64 size;                /*!< File size */
        gint64 size_open;           /*!< Size of uncompressed file */
        int db_version;             /*!< Version of database */

        GStringChunk *chunk;        /*!< String chunk */
    } lr_YumRepoMdRecord;

    typedef struct {
        char *revision;         /*!< Revision string*/
        char *repoid;           /*!< RepoId */
        char *repoid_type;      /*!< RepoId type ("sha256", ...) */
        GSList *repo_tags;      /*!< List of strings */
        GSList *content_tags;   /*!< List of strings */
        GSList *distro_tags;    /*!< List of lr_YumDistroTag* */
        GSList *records;        /*!< List with lr_YumRepoMdRecords */
    
        GStringChunk *chunk;    /*!< String chunk for repomd strings
                                     (Note: lr_YumRepomdRecord strings are stored
                                     in lr_YumRepomdRecord->chunk) */
    } lr_YumRepoMd;

Function prototypes changed from:

    lr_YumRepoMd lr_yum_repomd_init();
    void lr_yum_repomd_free(lr_YumRepoMd repomd);
    int lr_yum_repomd_parse_file(lr_YumRepoMd repomd, int fd);
    lr_YumRepoMdRecord lr_yum_repomd_get_record(lr_YumRepoMd repomd,
                                                const char *type);

To:

    lr_YumRepoMd *lr_yum_repomd_init();
    void lr_yum_repomd_free(lr_YumRepoMd *repomd);
    int
    lr_yum_repomd_parse_file(lr_YumRepoMd *repomd,
                             int fd,
                             lr_XmlParserWarningCb warningcb,
                             void *warningcb_data,
                             GError **err)
    lr_YumRepoMdRecord *lr_yum_repomd_get_record(lr_YumRepoMd *repomd, const char *type);

Removed functions:

    void lr_yum_repomd_clear(lr_YumRepoMd repomd);

### repoutil_yum.h

New function:

    double lr_yum_repomd_get_age(lr_Result *r);
    // Moved from the yum.h module

Function prototypes changed from:

    int lr_repoutil_yum_check_repo(const char *path);
    int lr_repoutil_yum_parse_repomd(const char *path, lr_YumRepoMd repomd);

To:

    int lr_repoutil_yum_check_repo(const char *path, GError **err);
    int lr_repoutil_yum_parse_repomd(const char *path, lr_YumRepoMd *repomd, GError **err);

### result.h

This types are structures (instead of pointers to structures) since now:

* ``lr_Result`` (instead of type ``struct _lr_Result``)

Function prototypes changed from:

    lr_Result lr_result_init();
    void lr_result_clear(lr_Result result);
    void lr_result_free(lr_Result result);
    int lr_result_getinfo(lr_Result result, lr_ResultInfoOption option, ...);

To:

    lr_Result *lr_result_init();
    void lr_result_clear(lr_Result *result);
    void lr_result_free(lr_Result *result);
    int lr_result_getinfo(lr_Result *result, lr_ResultInfoOption option, ...);

### util.h

Removed functions:

    int lr_vasprintf(char **strp, const char *format, va_list va)
    // Use g_vasprintf() or g_strdup_vprintf() instead

    int lr_asprintf(char **strp, const char *format, ...)
    // Use g_strdup_printf() instead

    int lr_ends_with(const char *str, const char *suffix)
    // Use g_str_has_suffix() instead

    char *lr_strconcat(const char *str, ...)
    // Use g_strconcat() instead

    char *lr_strndup(const char *str, size_t n);
    // Use g_strndup() instead

    char *lr_strdup(const char *str);
    // Use g_strdup() instead

### yum.h

This types are structures (instead of pointers to structures) since now:

* ``lr_YumRepo`` (instead of type ``struct _lr_YumRepo``)

Changed types:

    struct _lr_YumRepo {
        int nop;                /*!< Number of paths */
        lr_YumRepoPath **paths; /*!< Paths to repo files */
    
        char *repomd;           /*!< Path to repomd.xml */
        char *url;              /*!< URL from where repo was downloaded */
        char *destdir;          /*!< Local path to the repo */
        char *signature;        /*!< Path to signature if available and
                                     signature was downloaded (GPG check
                                     was enabled during repo downloading) */
        char *mirrorlist;       /*!< Mirrolist file */
    };

To:

    typedef struct {
        GSList *paths;      /*!< Paths to repo files. List of lr_YumRepoPath*s */
        char *repomd;       /*!< Path to repomd.xml */
        char *url;          /*!< URL from where repo was downloaded */
        char *destdir;      /*!< Local path to the repo */
        char *signature;    /*!< Path to signature if available and
                                 signature was downloaded (GPG check
                                 was enabled during repo downloading) */
        char *mirrorlist;   /*!< Mirrolist file */
    } lr_YumRepo;

Function prototypes changed from:

    lr_YumRepo lr_yum_repo_init();
    void lr_yum_repo_free(lr_YumRepo repo);
    const char *lr_yum_repo_path(lr_YumRepo repo, const char *type);
    void lr_yum_repo_append(lr_YumRepo repo, const char *type, const char *path);

To:

    lr_YumRepo *lr_yum_repo_init();
    void lr_yum_repo_free(lr_YumRepo *repo);
    const char *lr_yum_repo_path(lr_YumRepo *repo, const char *type);
    void lr_yum_repo_append(lr_YumRepo *repo, const char *type, const char *path);

Removed functions:

    void lr_yum_repo_clear(lr_YumRepo repo);
    
    double lr_yum_repomd_get_age(lr_Result *r);
    // Moved to the repoutil_yum.h module!

## Python API changes

### Support standard exceptions

Librepo now returns (in certain cases) standard python exceptions instead of LibrepoException.
The cases are:

* **IOError** for error codes: LRE_IO, LRE_CANNOTCREATEDIR, LRE_CANNOTCREATETMP
* **MemoryError** for error code: LRE_MEMORY
* **ValueError** for error codes: LRE_BADFUNCARG, LRE_BADOPTARG

This standard errors have as argument a tuple with four elements! (Last element is None)

### New exception tuple

The old one tuple:

    (return code - INT, error message - STR, extra information - ???)

is replaced by:

    (return code - INT, detailed error message - STR, general error message based on return code - STR)
    for LibrepoException and by:
    (return code - INT, detailed error message - STR, general error message based on return code - STR, None - NONE)
    for standard python exceptions like IOError, MemoryError, etc.
    (Because the IOError takes tuples that has number of elements <= 3 as IOError params and first item of the tuple uses as errno identifier. As you probably thought, the librepo error codes and the errno codes are not compatible. So prevent a confusion, we have to use tuple with 4 arguments for standard python errors)


### Removed constants:

    CHECKSUM_MD2

    LRI_LASTCURLERR
    LRI_LASTCURLMERR
    LRI_LASTCURLSTRERR
    LRI_LASTCURLMSTRERR
    LRI_LASTBADSTATUSCODE

### NEW - Debug handler:

Example of usage:

    import librepo

    def debug_function(msg, userdata):
        userdata["counter"] += 1
        print msg

    user_data = { 'counter': 0 }
    librepo.set_debug_log_handler(debug_function, user_data)

Note: the user_data param is optional and could be omitted:

    import librepo

    def debug_function(msg, _):
        print msg

    librepo.set_debug_log_handler(debug_function)

## TODO:

* Add support for GError ** to the other librepo modules
* More detailed Python exception messages (based on GErrors)