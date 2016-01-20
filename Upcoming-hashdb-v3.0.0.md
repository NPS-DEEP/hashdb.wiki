We are beginning work on *hashdb* v3.0.  This effort is driven based on results obtained during data analysis using hashdb Version 2.0 and SectorScope v0.5, showing high levels of false positives during block hash blacklist detection.  Specifically:

* Low-entropy data generates false positives.
* The number of blocks in a source that might actually be probative is not being tracked, so a meaningful match rating cannot be provided.
* Duplicate source files can be imported, skewing duplicate hash count values.

To address these issues, hashdb v3.0 will provide new support:

* Additional hash and source fields will be stored.

* Identical sources with differing filenames will not be stored.  Files will be recognized as unique based on their file hash.

In addition to improving the quality of analysis, these changes will help reduce database size and improve speed.

We expect *hashdb* v3.0 to be available in April 2016.
