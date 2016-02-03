A *hashdb* v3.0 database consists of block hash and source storage, settings, a log file, and performance information:

### LMDB Hash Store
The *LMDB Hash* store is a highly compressed optimized store of all the block hashes in the database.  When scanning for a hash, if it is not in this store, then it is not in the database.  Because of the degree of optimization, there can be false positives.  To compensate, *hashdb* reads the *LMDB Hash Information* store to be sure there is an actual match.

The *LMDB Hash* store is a hybrid B-Tree and List store:
* The `key` portion consists of the first few bits of the hash, with enough bits so that the `value` portion is not too large.
* The `value` portion consists of a list of the last few bytes of the hash, with enough bytes so that the bits of the hash in the `key` and the bytes of the hash in the `value` collectively identify the hash as present with a sufficiently low false positive rate.

The *LMDB Hash* store has two tuning parameters, `hash prefix bits` and `hash suffix bytes`:

* `hash prefix bits` is the number of bits of the hash prefix to use as the key in the store.  The idea is to select a value given the size of the database so that the average number of hashes with this prefix is slightly greater than 0, for example 20.  For example if you expect 5 billion hashes, you might select 28 because (5 billion)/(2^28)=18.6, which is near 20.
* `hash suffix bytes` is the number of bytes of the hash suffix to store in the set of values of hash suffixes for this hash key.  The idea is to store as few suffix bytes as possible while minimizing false positives.  For example if you expect 5 billion hashes, you might select 3 bytes because (5 billion / (2^((28 prefix bits) + 8*(3 suffix bytes)))) = 5 billion / 2^52 = 0.00011% false positive rate, about 1 in 1 million.

Whenever a hash is found in the *LMDB Hash* store, *hashdb* reads the *LMDB Hash Information* store to make sure the hash really exists.  The *LMDB Hash* store should be tuned with an acceptably low false positive rate to minimize unnecessary accesses to the slower *LMDB Hash Information* store.

### LMDB Hash Information Store
The *LMDB Hash Information* store is a store of all hashes and their associated data and source information:

* The `key` portion consists of a block hash, in binary.
* The `value` portion contains metadata fields about the hash plus a list of locations in sources where the block was identified.  Specifically, the `value` portion consists of:
  * `low_entropy_label` A label indicating how the block has been identified as having low entropy, or blank if none.
  * `entropy` The calculated entropy for the block.
  * `block_label` A label identifying information about the block.  Users may wish to examine the `block_label` and the `entropy` value together to determine whether to provide a `low_entropy_label`.
  * A list of source IDs and file offset pairs indicating places where the block was identified.

These tuning parameters help control the size of the *LMDB Hash Information* store:
* `max_id_offset_pairs` limits the number of source ID, file offset pairs that are stored for a hash, placing a cap on the maximum size of a `value`.
* `block_size` is used to scale down the file offset value so that it fits in less bits of storage.  Additionally, all numbers in all LMDB stores are encoded using Protocol Buffers, ref. https://developers.google.com/protocol-buffers/.

### LMDB Source ID Store
The *LMDB Source ID* store maps source file hash values to source IDs.  We use source IDs in the *LMDB Hash Information* store because they are significantly shorter than source file hashes.  We wouldn't need source IDs if we didn't make this optimization.

* The `key` is the `file_binary_hash`.
* The `value` is the `source_id`.

### LMDB Source Data Store
The *LMDB Source Data* store holds all the metadata about sources:
* The `key` is the `source_id`.
* The `value` consists of these fields:
  * `file_binary_hash` The source file hash associated with this source ID, in binary.
  * `filesize` The size of the source file, in bytes.
  * `file_type` A label indicating the type of the file, user defined.
  * `low_entropy_count` The number of block hashes stored for this source which are considered to be of low entropy.  Users may wish to set `low_entropy_count` to the number of blocks of a source that have a value defined in their `low_entropy_label`.

### LMDB Source Name Store
The *LMDB Source Name* store maps source IDs to source names.  This store allows us to not re-import hashes from the same source and also allows us to see the list of source names that are of the same source.
* The `key` is the `source_id`.
* The `value` is the list of all source names attributed to this source, where names are:
  * `repository_name` A label indicating the source repository.
  * `filename` The path to this source.

### Settings
`settings.json` stores *hashdb* settings, including the database version.  The current default is: `{"settings_version":3, "sector_size":512, "block_size":512, "max_id_offset_pairs":100000, "hash_prefix_bits":28, "hash_suffix_bytes":3}`

### Log
`log.txt` contains a log of all actions applied to the database.  Specifically, a log entry is appended every time a database is opened for import and then closed.

### Timestamp
`timestamp.json` is not part of the *hashdb* database.  It is created by the *hashdb* tool by some of the *hashdb* commands and contains timing data useful for performance analysis.
