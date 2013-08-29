## 1st generation

* Can download only single package at time

API:

    gboolean
    lr_download_package(LrHandle *handle,
                        const char *relative_url,
                        const char *dest,
                        LrChecksumType checksum_type,
                        const char *checksum,
                        gint64 expectedsize,
                        const char *base_url,
                        gboolean resume,
                        GError **err);

## 2nd generation

* Can download multiple packages at time from different mirrors
* But the mirrors came only from a single repo (multiple URLs) or single base url (one URL) can be used

API:

    LrPackageTarget *
    lr_packagetarget_new(const char *relative_url,
                         const char *dest,
                         LrChecksumType checksum_type,
                         const char *checksum,
                         gint64 expectedsize,
                         const char *base_url,
                         gboolean resume,
                         LrProgressCb progresscb,
                         void *cbdata,
                         GError **err);

    gboolean
    lr_download_packages(LrHandle *handle,
                         GSList *targets,
                         LrPackageDownloadFlag flags,
                         GError **err);

## 3rd generation (proposal)

* Can download multiple packages at time from different mirrors
* Each package could be downloaded from different set of URLs (from different repo)
* Each package uses network configuration (proxy, timeouts, etc.) from handle related to it.

API:

    LrPackageTarget *
    lr_packagetarget_new_v2(LrHandle *handle,
                            const char *relative_url,
                            const char *dest,
                            LrChecksumType checksum_type,
                            const char *checksum,
                            gint64 expectedsize,
                            const char *base_url,
                            gboolean resume,
                            LrProgressCb progresscb,
                            void *cbdata,
                            GError **err);

    gboolean
    lr_download_packages_v2(GSList *targets,
                            LrPackageDownloadFlag flags,
                            GError **err);
