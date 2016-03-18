**DRAFT**

*hashdb* Version 3.0.0 provides significant functional and performance improvements over v2.0.1:

* False positive block matches may be evaluated because metadata about hashes and sources are now being stored:
  * Block labels and block entropy values indicate characteristics about data blocks.
  * Source type and the nonprobative count of a source indicate the density of useful blocks within a source.
* Sources are now tracked by source hash rather than by name.  This fixes two problems:
  * By not storing duplicates, source relevance and similarity between sources may be weighed.
  * Groups of identical sources are readily identified.
* Bulky output from scans has been significantly reduced:
  * Information about matched sources and hashes are returned only once and are not reprinted if a source or hash is matched again.
  * Information is returned in the more condensed JSON format rather than in XML.
* A complete *hashdb* API is now available for C++ and Python.
  * A scan interface supports scan functions and functions for reading all hash and source information.
  * An import interface supports functions for importing hash and source information.
  * Free functions support access to settings and higher-layer capabilities.
* The database has been retuned to improve scan and import speed:
  * Several tuned scan interfaces are available:
    * `find_expanded_hash` scans for matches and returns complete match information in JSON format.  Matched sources and hashes are cached so that information is not reprinted in other matches.
    * `find_hash` returns match information in a data structure.
    * `find_hash_count` only returns a match count and does not take time to parse match information into a data structure.
    * `find_approximate_hash_count` is fast because it does not read the hash information store when there is a match, but it can have false positives in its matching and in its count.
  * The Bloom filter has been removed in favor of the dense hash store.
* The build process has been restructured to support parallel build trees (VPATH builds).  The goal is to support compiling to additional targets such as the ARM processor.
