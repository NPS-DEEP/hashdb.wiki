## LMDB Data Store Managers (INTERNAL)
**LMDB data store managers provide low-level interfaces used by the hashdb library and are not visible at the hashdb interface.  They are described here for completeness.**

### Data Types
The following data types are defined.

* `id_offset_pair_t: typedef pair<source_id, file_offset> id_offset_pair_t`
* `id_offset_pairs_t: typedef set<id_offset_pair_t> id_offset_pairs_t`

### File Mode
LMDB data stores open in one of three modes.
* `file_mode_t {READ_ONLY, RW_NEW, RW_MODIFY}`

### LMDB Hash Manager
See if a block hash is likely to be present, find probable approximate source count.

`key=first 8 bytes of binary hash, data=set of last 8 bytes of binary hash matching the hash prefix in the key.`

* `lmdb_hash_manager_t(hashdb_dir, file_mode)`
* `void insert(binary_hash, source_count, &changes)`
* `size_t find(binary_hash)` - return approximate source count else 0, can be wrong
* `size_t size()`

### LMDB Hash Data Manager
Look up information associated with a given block hash.

`key=binary_hash, data=(entropy, block_label, set(source_id, file_offset))`

* `lmdb_hash_data_manager_t(hashdb_dir, file_mode)`
* `size_t insert(binary_hash, source_id, file_offset, entropy, block_label, &changes)` - change if different, return source count
* `bool find(binary_hash, &entropy, &block_label, &id_offset_pairs_t)`
* `bool find_begin(&binary_hash)`
* `bool find_next(last_binary_hash, &binary_hash)`
* `size_t size()`

### LMDB Source ID Manager
Look up source ID from file binary hash.

`key=file_binary_hash, data=source_id`

* `lmdb_source_id_hash_manager_t(hashdb_dir, file_mode)`
* `bool insert(file_binary_hash, &source_id, &changes)` - true if a new source ID is created
* `bool find(file_binary_hash, &source_id)` - true if found else false and zero
* `size_t size()`

### LMDB Source Data Manager
Look up source data from source ID.

`key=source_id, data=(file_binary_hash, filesize, file_type, nonprobative_count)`

* `lmdb_source_data_manager_t(hashdb_dir, file_mode)`
* `void insert(source_id, file_binary_hash, filesize, file_type, nonprobative_count, &changes)` - change if different
* `bool find(source_id, &file_binary_hash, &filesize, &file_type, &nonprobative_count)` - false on no source ID
* `bool find_begin(&source_id)` - false if empty
* `bool find_next(&source_id)` - fail if already at end
* `size_t size()`

### LMDB Source Name Manager
Look up a set of source names given a source ID.

`key=source_id, data=(source_names_t)`.

* `lmdb_source_name_manager_t(hashdb_dir, file_mode)`
* `void insert(source_id, repository_name, filename, &changes)`
* `bool find(source_id, &source_names_t)` - false on no source ID
* `size_t size()`