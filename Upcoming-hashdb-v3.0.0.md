*hashdb* v3.0 will be available soon.  *hashdb* v3.0 provides new capability, in particular:

* The number of non-probative blocks in a source is now being tracked, allowing an estimation of meaningful match density.
* Hashes from multiple sources are no longer imported in duplicate because sources are now being tracked by source file hash.
* A *hashdb* library is provided for C++ and Python.

If you would like to experiment with *hashdb* v3.0 pre-release, please follow section **Developers** under [[Installing-hashdb]] but use the **new_hashdb_3.0** branch by typing `git checkout new_hashdb_3.0`.

Note: Test `test_py/performance_analysis.py` fails with `SIGSEGV` in file `liblmdb/mdb.c` line 7424 when compiled using gcc 5.3.1 2015 12 07 Red Hat 5.3.1-2 (GCC).  This test passes with GCC 4.8.3, CLANG, and Darwin compilers.

We expect *hashdb* v3.0 to be available in April 2016.
