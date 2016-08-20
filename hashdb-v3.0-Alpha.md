*hashdb* v3.0 Alpha 7 is now available.
### Added in Alpha 9:
* gzip is added.  base64 will not be added.
* Recursion paths are fixed and they work with **SectorScope**.
* Mac compiles with Homebrew, but Python bindings do not work.
* Serial file image types such as `.001`, `.000`, and `.001.vmdk` will not be supported.

### Added in Alpha 7:
* `count` values are tracked for hashes even when source file offsets are not recorded.
* `sub_count` values are tracked for each source of each hash for recording count contributions from individual sources.
* File offsets actually tracked may be less than `count` and are limited by configuration variables `max_count` and `max_sub_count`.  Also, due to a LMDB data storage limitation, no more than 50 file offsets may be stored for a given source for a hash.
* JSON structures and API interfaces change.

### Added less recently:
* Recursive decompression, but only zip is in place, need gzip, base64.
* scan_stream is reworked.  It is now compatible with Windows.
* `ingest`, `scan_image`, and `read_bytes` interfaces are implemented, removing the requirement for **bulk_extractor**.
* Block entropy is now calculated.  There is no entropy scaling.  Entropy is now a float instead of an integer.
* a `zero_count` field is added for tracking the number of source blocks containing bytes of all zeros.
* Now, bytes of all zero are skipped instead of bytes of all the same value.
* An ingest option is provided to disable capability:
    * Calculating block label flags.
    * Calculating entropy.
    * Recursively decompressing and reprocessing data such as `.zip` content.
* A scan_image option is provided to disable capability:
    * Recursively decompressing and reprocessing data such as `.zip` content.
* We will not add performance optimizations: prefetch thread, SEC_LARGE_PAGES in LMDB.

### Still needed for the v3.0 release:
* User acceptance, user testing.
* Python bindings for Mac may be worked out or may be left as a deficiency.

### Recommended links:
* *hashdb* v3.0 Users Manual (DRAFT): [here](http://digitalcorpora.org/downloads/hashdb/hashdb_um.pdf) covering topics including:
    * What's new in *hashdb* v3.0.
    * *hashdb* tool commands.
    * **Python** and **C++** API interfaces.
    * JSON syntax used in commands and API.
    * Configuration settings.
* Commands quick-reference: [here](http://digitalcorpora.org/downloads/hashdb/hashdb_quick_reference.pdf).
