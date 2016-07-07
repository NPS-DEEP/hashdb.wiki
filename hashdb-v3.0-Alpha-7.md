*hashdb* alpha7 supports tracking count fields applied to a stored hash even when the maximum count for the hash has been reached.  Alpha6 provided an `approximate_count` field, but it was unacceptable because it would stop growing when max count had been reached.  Here is a summary of changes:

* *hashdb* JSON and API interfaces change.
* Now a maximum number of 1,000 source offsets can be stored for a source for a given hash.  If a source is imported and it has over 1,000 identical blocks, no more than 1,000 of them can be stored.
* `approximate_count` is replaced with `estimated_count`.  This value is expected to be correct.  It can be wrong on a partial-hash-value collision.  It might be able to become wrong during database manipulation commands.
* `count` is split into `count` - total count of (source, offset) tuple references, and `num_sources` - number of sources.

This page attempts to document the transition to alpha7, is subject to change, and may be deleted once alpha7 is in place.  Feedback on variable names, etc. is encouraged.

# LMDB hash data manager (below libhashdb)
This manager is used by libhashdb, is below libhashdb, and is not visible at the *hashdb* interface.

* type: `source_id_offset_t`: `struct source_id_offset_t { source_id, set<file offset> }`
* type: `source_id_offsets_t`: `typedef set<source_id_offset_t> source_id_offsets_t`
* rename `binary_hash` to `block_hash`
* constructor: `max_id_offset_pairs` -> `max_count` and `max_count_per_source`
* `find`: `bool find(block_hash, &entropy, &block_label, &id_offset_pairs)` -> `bool find(block_hash, &entropy, &block_label, &source_id_offsets_t)`
* `find_count`: `size_t find_count(block_hash)` -> `void find_count(block_hash, &count, &num_sources)`
* `insert`: `size_t insert(block_hash, source_id, file_offset, entropy, block_label, &changes)` -> `size_t insert(block_hash, entropy, block_label, source_id, sub_count, set<file offset>, &changes)`
* `binary_hash first_hash()` stays the same.
* `binary_hash next_hash(previous binary_hash)` stays the same.
* `size()` stays the same.  The value returned will be the number of hash data records.

# Settings

* `max_source_offset_pairs` splits into `max_count` and `max_count_per_source`

# hashdb import manager

* type: `struct source_offset_t { file_hash, sub_count, set<file offset> }`
* type: `typedef set<source_offset_t> source_offsets_t`
* Rename `binary_hash` to `block_hash`.
* Rename `file_binary_hash` to `file_hash`.
* constructor: same.
* `insert_source_name` same.
* `insert_source_data` same.
* `insert_hash(block_hash, file_hash, file_offset, entropy, block_label)` -> `insert_hash(block_hash, entropy, block_label, file_hash, sub_count, set<file offset>)`
* `import_json`: The `file_hash` syntax stays the same.  The `block_hash` syntax changes: the `source_offset_pairs` portion changes to `source_offsets`:

        {
          "block_hash": "c313ac...",
          "entropy": 2.5,
          "block_label": "W",
          "source_offset_pairs": ["b9e7...", 0, "b9e7...", 4096]
        }

    changes to

        {
          "block_hash": "c313ac...",
          "entropy": 2.5,
          "block_label": "W",
          "source_offsets": ["b9e7...", 2, [0, 4096]]
        }

    where `source_offsets` is an array of triplets, each triplet containing:

    * The file hash.
    * The portion of the count contributed by this source.
    * A list of file offsets where this source matches this hash.

* `size()`, `size_hashes()`, `size_sources()` are unchanged.

# Scan manager

* type: `struct source_offset_t { file_hash, set<file offset> }`
* type: `typedef set<source_offset_t> source_offsets_t`
* `find_hash`: `bool find_hash(block_hash, entropy, block_label, &source_offset_pairs)` -> `bool find_hash(block_hash, entropy, block_label, count, &source_offsets)`
* `export_hash_json`: the `source_offset_pairs` portion of JSON output changes to `source_offsets`, see `block_hash` in `import_json`.
* `export_source_json`: Unchanged.
* `find_hash_count`: `size_t find_hash_count(block_hash)` -> `void find_hash_count(block_hash, count, num_sources)`
* `find_estimated_hash_count`: `size_t find_approximate_hash_count(block_hash)` -> `size_t find_estimated_hash_count(block_hash)` where returned value now is not logarithmic and is not truncated by max `m`.
* `find_source_data`: Unchanged.
* `find_source_names`: Unchanged.
* `find_hash_json`: `string find_hash_json(mode, block_hash)`: Some JSON modes and JSON output change:

    `EXPANDED` mode: The `source_offset_pairs` portion of JSON output changes to `source_offsets`:

        {
          "block_hash": "c313ac...",
          "entropy": 2.5,
          "block_label": "W",
          "source_list_id": 57,
          "sources": [{
            "file_hash": "f7035a...",
            "filesize": 800,
            "file_type": "exe",
            "zero_count": 1,
            "nonprobative_count": 2,
            "names": ["repository1", "filename1", "repo2", "f2"]
          }],
          "source_offset_pairs": ["f7035a...", 0, "f7035a...", 512]
        }

    changes to:

        {
          "block_hash": "c313ac...",
          "entropy": 2.5,
          "block_label": "W",
          "source_list_id": 57,
          "sources": [{
          "file_hash": "f7035a...",
          "filesize": 800,
          "file_type": "exe",
          "zero_count": 1,
          "nonprobative_count": 2,
          "names": ["repository1", "filename1", "repo2", "f2"]
        }],
        "source_offsets": ["f7035a...", 2, [0, 512]]
        }

    `EXPANDED_OPTIMIZED`: See `EXPANDED`.  The source and hash optimizations are the same as before.

    `COUNT_ONLY`: Additional `num_sources` field is added, for example:

        { "block_hash": "c313ac...", "count": 10, "num_sources": 2 }

    `APPROXIMATE_COUNT` renames to `ESTIMATED_COUNT`.  JSON output is unchanged.

* `first_hash`, `next_hash`, `first_source`, `next_source`, `size`, `size_hashes`, `size_sources` unchanged.

# Scan stream
Modes and JSON output change, see `find_hash_json`, above.