*hashdb* alpha7 supports tracking count fields applied to a stored hash even when the maximum count for the hash has been reached.  Alpha6 provided an `approximate_count` field, but it stopped growing when max count has been reached.  Here is a summary of changes:

* *hashdb* JSON and API interfaces change.
* A maximum number of source offsets that can be stored for a source for a given hash is imposed.
* `approximate_count` is replaced with `num_references`.
* `count` is split into `num_sources` and `num_references`.

This page attempts to document this transition, is subject to change, and may be deleted once alpha7 is in place.  Feedback on variable names, etc. is encouraged.

# LMDB hash data manager

* rename `binary_hash` to `block_hash`
* constructor: `max_id_offset_pairs` -> `max_references_per_source, max_references`
* Structure: `struct source_id_reference_t { source_id, set<file offset> }`
* Structure: `typedef set<source_id_reference_t> source_id_references_t`
* `find(block_hash, entropy, block_label, id_offset_pairs)` -> `find(block_hash, entropy, block_label, source_id_reference_t)`
* `size_t find_count(block_hash)` -> `void find_count(block_hash, &num_sources, &num_references)
* `insert(block_hash, source_id, file_offset, entropy, block_label, &changes)` -> `insert(block_hash, file_hash, set<file offset>, entropy, block_label, &changes)
* `binary_hash first_hash()` stays the same.
* `binary_hash next_hash(previous binary_hash)` stays the same.
* `size()` stays the same.  The value returned will be the number of hash data records.

# hashdb import manager

* Rename `binary_hash` to `block_hash`.
* Rename `file_binary_hash` to `file_hash`.
* Structure: `struct source_reference_t { file_hash, set<file offset> }`
* Structure: `typedef set<source_reference_t> source_references_t`
* constructor: same.
* `insert_source_name` same.
* `insert_source_data` same.
* `insert_hash(block_hash, file_hash, file_offset, entropy, block_label)` -> `insert_hash(block_hash, file_hash, set<file offset>, entropy, block_label)`
* `import_json`: the `source_offset_pairs` portion of JSON output changes to `source_references`:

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
        "source_references": ["f7035a...", [0, 512]]
        }

    The source and hash optimizations in expanded optimized mode stay the same.
* `size()`, `size_hashes()`, `size_sources()` stay the same.