*hashdb* v3.0 database consists of block hash storage, source storage, metadata, configuration, logging, and performance:

### LMDB Hash Store
The *LMDB Hash* store is a highly compressed optimized store of all the block hashes in the database.  When scanning for a hash, if it is not in this store, then it is not in the database.  Because of the degree of optimization, there can be false positives.  A false positive indicates that a hash is probably in the database.  *hashdb* reads the *LMDB Hash Data* store to be sure.

The *LMDB Hash* store is a hybrid B-Tree and List store:
* The `key` portion consists of the first few bits of the hash, with enough bits so that the `value` portion is not too large.
* The `value` portion consists of a list of the last few bytes of the hash, with enough bytes so that the bits of the hash in the `key` and the bytes of the hash in the `value` collectively identify the hash as present with a sufficiently low false positive rate.

The *LMDB Hash* store has two tuning parameters, `hash prefix bits` and `hash suffix bytes`:

* `hash prefix bits` is the number of bits of the hash prefix to use as the key in the store.  The idea is to select a value given the size of the database so that the average number of hashes with this prefix is slightly greater than 0, for example 20.  For example if you expect 5 billion hashes, you might select 28 because (5 billion)/(2^28)=18.6, which is near 20.
* `hash suffix bytes` is the number of bytes of the hash suffix to store in the set of values of hash suffixes for this hash key.  The idea is to store as few bytes as possible while minimizing false positives.  For example if you expect 5 billion hashes, you might select 3 bytes because (5 billion / (2^((28 prefix bits) + 8*(3 suffix bytes)))) = 5 billion / 2^52 = 0.00011% false positive rate, about 1 in 1 million.
* `<hashdb.hdb>` The new block hash database to create.

Whenever a hash is found in the *LMDB Hash* store, *hashdb* reads the *LMDB Hash Data* store to make sure the hash really exists.  The *LMDB Hash* store should be tuned with an acceptably low false positive rate to minimize unnecessary accesses to the slower *LMDB Hash Data* store.

### LMDB Hash Data Store
The *LMDB Hash Data* store is a store of all hashes and their associated data and source information:

* The `key` portion consists of a full block hash, in binary.
* The `value` portion contains metadata fields about the hash plus a list of locations in sources where the block was identified.  Specifically, the `value` portion consists of:
  * `low_entropy_label` A label indicating how the block has been identified as having low entropy, or blank if none.
  * `entropy` The calculated entropy for the block.
  * `block_label` A label identifying information about the block.  Users may wish to consider the `block_label` and the `entropy` value to determine whether to provide a `low_entropy_label`.
  * A list of source IDs and file offset pairs indicating places where the block was identified.

Tuning parameters help control the size of the *LMDB Hash Data* store:
* `max_id_offset_pairs` limits the number of source ID, file offset pairs that are stored for a hash, placing a cap on the maximum size of a `value` stored.
* `block_size` scales down the file offset value so that it fits in less bits of storage.  Additionally, all numbers in all LMDB stores are encoded using Protocol Buffers, ref. https://developers.google.com/protocol-buffers/.