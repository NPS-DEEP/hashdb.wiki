*hashdb* v3.0 pre-Alpha is now available.

### Recommended links:
* New in *hashdb* v3.0: [[hashdb v3.0 Release Notes (DRAFT)]].
* *hashdb* v3.0 Users Manual (DRAFT): [here](http://digitalcorpora.org/downloads/hashdb/experimental/hashdb_um.pdf).
* Commands: [[hashdb v3.0 Commands]].
* Commands quick-reference: [here](http://digitalcorpora.org/downloads/hashdb/experimental/hashdb_quick_reference.pdf).
* JSON syntax used in commands and API: [[hashdb v3.0 JSON Data]].
* Configuration settings: [[hashdb v3.0 Configuration Settings]].
* The **Python** and **C++** API reference: [[hashdb v3.0 API]].
* Installing the pre-Alpha preview of *hashdb* v3.0: [[Installing hashdb 3.0]].

### Still needed for the v3.0 Alpha release:
* Provide the *hashdb* Python module for Windows.
* Run more tests.

### Still needed for the v3.0 release:
* Write the hasher (unthreaded) and integrate it into the import and scan functions.
* Implement the `import_dir` command which requires the hasher.
* Make the hasher threaded.
* Add performance optimizations: prefetch thread, SEC_LARGE_PAGES in LMDB.
* Evaluate API usability.  Consider adding pipes to improve Python flow.
* Run more tests.
* Users Manual.

### Known deficiencies:
* Test `test_py/performance_analysis.py` fails with `SIGSEGV` in file `liblmdb/mdb.c` line 7424 when compiled using gcc 5.3.1 2015 12 07 Red Hat 5.3.1-2 (GCC) on Fedora 23.  This test passes with GCC 4.8.3, CLANG, and Darwin compilers.  Workaround: use an alternate compiler.

