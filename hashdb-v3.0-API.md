*hashdb* provides interfaces for **C++** and **Python**:

* C++ users include interface file `hashdb.hpp` and link `libhashdb`.
* Python users import package `hashdb`.

hashdb interfaces use the `hashdb` namespace, are defined in `hashdb.hpp`, and are linked using the `libhashdb` library.  Interfaces can assert on unexpected error.

Interfaces support import, scan, timestamp, and miscellaneous functions.  For more detail, please see *hashdb* header file `hashdb.hpp` at https://github.com/NPS-DEEP/hashdb/blob/new_hashdb_3.0/src_libhashdb/hashdb.hpp.

### Import
Import hashes.  Interfaces use lock for DB safety.  The destructor appends changes to change log.

* `import_manager_t(hashdb_dir, cmd)`
* `void insert_source_name(file_binary_hash, repository_name, filename)`
* `void insert_source_data(file_binary_hash, filesize, file_type, nonprobative_count)` - change if different
* `void insert_hash(binary_hash, file_binary_hash, file_offset, entropy, block_label)` - change if different
* `bool insert_hash_json(json_hash_string, &error_message)`
* `bool insert_source_json(json_source_string, &error_message)`
* `string sizes()` - return number of entries in LMDB databases
* `~import_manager_t()` - append changes to change log at `hashdb_dir/log.dat`

### Scan
Scan for hashes.  Provide read-only access to hash and source data stores.

* `scan_manager_t(hashdb_dir)`
* `bool find_expanded_hash(binary_hash, &expanded_text)` - find and return JSON text
* `bool find_hash(binary_hash, &entropy, &block_label, &source_offset_pairs_t)`
* `bool find_hash_json(binary_hash, &json_hash_string)`
* `size_t find_approximate_hash_count(binary_hash)` - return approximate hash count else zero, can be wrong
* `size_t find_hash_count(binary_hash)` - return hash count else zero
* `bool find_source_data(file_binary_hash, &filesize, &file_type, &nonprobative_count)` - false on no source ID
* `bool find_source_names(file_binary_hash, &source_names_t)` - false on no source ID
* `bool find_source_json(file_binary_hash, &json_source_string)`
* `bool hash_begin(&binary_hash)`
* `bool hash_next(last_binary_hash, &binary_hash)`
* `bool source_begin(&file_binary_hash)`
* `bool source_next(last_file_binary_hash, &file_binary_hash)`
* `string sizes()` - return number of entries in LMDB databases
* `size_t size_hashes()` - return number of hashes
* `size_t size_sources()` - return number of sources

### Settings
Hold hashdb settings.

* `settings_t()` - create a settings object with default values.

### Timestamp
Provide timestamp support.  Timestamp support may be removed in the future.
* `timestamp_t()`
* `string stamp(text)`

### Support Functions
* `extern C char* version()` - Return the hashdb version.
* `bool create_hashdb(hashdb_dir, settings, &error_message)` - Create a hash database given settings.  Return true and "" else false and reason for failure.
* `bool read_settings(hashdb_dir, &settings, &error_message)` - Query settings else false and reason for failure.
* `print_enviornment(command_line_string, &ostream)` - print command and environment to output stream. - this interface may be removed.
* `import_recursive_dir(hashdb_dir, whitelist_dir, min_entropy, max_entropy, repository_name, import_path)` - import from path to hashdb


### Data Types
The following data types are defined.

* `source_offset_pair_t: typedef pair<file_binary_hash, file_offset> id_offset_pair_t`
* `source_offset_pairs_t: typedef set<source_offset_pair_t> source_offset_pairs_t`
* `source_name_t: typedef pair<repository_name, fillename> source_name_t`
* `source_names_t: typedef set<source_name_t> source_names_t`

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