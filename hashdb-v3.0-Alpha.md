*hashdb* v3.0 Alpha is now available.

### Still needed for the v3.0 release:
* Built-in Import and Scan capability so *hashdb* can run without **bulk_extractor**:
    * Import: Implement the `import_dir` command and API to import hashes from files in a directory.
    * Scan: Implement the `scan_image` command and API to scan hashes from a media image or file.
* The `scan_stream()` Python interface fails on Windows because the file descriptor gets dropped.  For now, on Windows, use `scan_stream_f()` instead.
* Python bindings for Macintosh.
* Write the hasher (unthreaded) and integrate it into the import and scan functions.
* Make the hasher threaded.
* Add performance optimizations: prefetch thread, SEC_LARGE_PAGES in LMDB.
* Evaluate API usability.  Consider adding pipes to improve Python flow.
* Run more tests.
* Users Manual.

### Recommended links:
* *hashdb* v3.0 Users Manual (DRAFT): [here](http://digitalcorpora.org/downloads/hashdb/hashdb_um.pdf) covering topics including:
    * What's new in *hashdb* v3.0.
    * *hashdb* tool commands.
    * **Python** and **C++** API interfaces.
    * JSON syntax used in commands and API.
    * Configuration settings.
* Commands quick-reference: [here](http://digitalcorpora.org/downloads/hashdb/hashdb_quick_reference.pdf).
