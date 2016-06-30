*hashdb* alpha7 supports tracking count fields applied to a stored hash even when the maximum count for the hash has been reached.  Alpha6 provided an `approximate_count` field, but it stopped growing when max count has been reached.  Here is a summary of changes:

* *hashdb* JSON and API interfaces change.
* A maximum number of source offsets that can be stored for a source for a given hash is imposed.
* `approximate_count` is replaced with `num_references`.
* `count` is split into `num_sources` and `num_references`.

This page attempts to document this transition, is subject to change, and may be deleted once alpha7 is in place.  Feedback on variable names, etc. is encouraged.

# LMDB
## hash data manager

* constructor: `max_id_offset_pairs` -> `max_references_per_source, max_references`
* Structure: `struct source_id_reference_t { file_hash, set<file offset> }`
* Structure: `typedef set<source_id_reference_t> source_id_references_t`
* `find(block_hash, entropy, block_label, id_offset_pairs) `->` find(block_hash, entropy, block_label, source_id_reference_t)`