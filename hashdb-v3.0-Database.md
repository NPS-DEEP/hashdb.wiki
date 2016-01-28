*hashdb* v3.0 database consists of block hash storage, source storage, metadata, configuration, logging, and performance:

### LMDB Hash Store
The *LMDB Hash* store is a highly compressed optimized store of all the block hashes in the database.  When scanning for a hash, it is not in the database if it is not in this store.  Because of the degree of optimization, this store can have false positives, requiring verification in the *LMDB Hash Data* store.

The *LMDB Hash* store is a hybrid of a B-Tree and List store:
* The `key` portion consists of the first few bits of the hash, with enough bits so that the `value` portion is not too large.
* The `value` portion consists of a list of the last few bytes of the hash, with enough bytes so that the bits of the hash in the `key` and the bytes of the hash in the `value` collectively identify the hash as present with a sufficiently low false positive rate.

The *LMDB Hash* store has two tuning parameters, `hash prefix bits` and `hash suffix bytes`:

* `hash prefix bits` is the number of bits of the hash prefix to use as the key in the store.  The idea is to select a value given the size of the database so that the average number of hashes with this prefix is slightly greater than 0, for example 20.  For example if you expect 5 billion hashes, you might select 28 because (5 billion)/(2^28)=18.6, which is near 20.
* `hash suffix bytes` is the number of bytes of the hash suffix to store in the set of values of hash suffixes for this hash key.  The idea is to store as few bytes as possible while minimizing false positives.  For example if you expect 5 billion hashes, you might select 3 bytes because (5 billion / (2^((28 prefix bits) + 8*(3 suffix bytes)))) = 5 billion / 2^52 = 0.00011% false positive rate, about 1 in 1 million.
* `<hashdb.hdb>` The new block hash database to create.

Whenever a hash is found in the *LMDB Hash* store, *hashdb* reads the *LMDB Hash Data* store to make sure the hash really exists.  The *LMDB Hash* store should be tuned with an acceptably low false positive rate to minimize unnecessary accesses to the slower *LMDB Hash Data* store.

### LMDB Hash Data Store
The *LMDB hash data* store is a store of all hashes and their associated data and source information.