*hashdb* v3.0 Alpha 4 is now available.
### Added in Alpha 4:
* `ingest`, `scan_image`, and `read_bytes` interfaces are implemented, removing the requirement for **bulk_extractor**.
* Block entropy is now calculated.
* a `zero_count` field is added for tracking the number of source blocks containing bytes of all zeros.

### Still needed for the v3.0 release:
* `scan_image` and `ingest` commands do not recursively decompress and ingest source data, for example `.zip` content.
* An option may be provided to enable/disable the following capabilities:
    * Calculating block label flags.
    * Calculating entropy.
    * Recursively decompressing and reprocessing data such as `.zip` content.
* More serial file image types may or may not be supported, such as `.001`, `.000`, and `.001.vmdk`.
* The `scan_stream()` Python interface fails on Windows because the file descriptor gets dropped.  For now, on Windows, use `scan_stream_f()` instead.
* Port to Macintosh.
* Python bindings for Macintosh.
* May or may not add performance optimizations: prefetch thread, SEC_LARGE_PAGES in LMDB.
* Run more tests.
* Proofread the Users Manual.

### Recommended links:
* *hashdb* v3.0 Users Manual (DRAFT): [here](http://digitalcorpora.org/downloads/hashdb/hashdb_um.pdf) covering topics including:
    * What's new in *hashdb* v3.0.
    * *hashdb* tool commands.
    * **Python** and **C++** API interfaces.
    * JSON syntax used in commands and API.
    * Configuration settings.
* Commands quick-reference: [here](http://digitalcorpora.org/downloads/hashdb/hashdb_quick_reference.pdf).
