*hashdb* provides interfaces for **C++** and **Python**:

* C++ users include interface file `hashdb.hpp` and link `libhashdb`.
* Python users import package `hashdb`.

Interfaces support import, scan, timestamp, and miscellaneous functions.  For more detail, please see *hashdb* header file `hashdb.hpp` at https://github.com/NPS-DEEP/hashdb/blob/new_hashdb_3.0/src_libhashdb/hashdb.hpp.

### Import
Import hashes.  Interfaces use lock for DB safety.  Destructor appends changes to change log.

* `import_manager_t(hashdb_dir)`
* `pair(bool, source_id) insert_source_id(file_binary_hash)` - false if already there
* `void insert_source_name(source_id, repository_name, filename)`
* `void insert_source_data(source_id, file_binary_hash, filesize, file_type, low_entropy_count)` - change if different
* `void insert_hash(binary_hash, source_id, file_offset, entropy, block_label)` - change if different
* `string size()` - return sizes of LMDB databases
* `~import_manager_t()` - append changes to change log at `hashdb_dir/log.dat`

### Scan
* `scan_manager_t(hashdb_dir)`
* `bool find_expanded_hash(binary_hash, expanded_text&)` - find and return JSON text
* `bool find_hash(binary_hash, entropy&, block_label&, id_offset_pairs_t&)`
* `size_t find_approximate_source_count(binary_hash)`
* `bool find_source_data(source_id, file_binary_hash&, filesize&, file_type&, low_entropy_count&)` - false on no source ID
* `bool find_source_names(source_id, source_names_t&)` - false on no source ID
* `pair(bool, source_id) find_source_id(file_binary_hash)`
* `pair(bool, binary_hash) hash_begin()`
* `pair(bool, binary_hash) hash_next(last_binary_hash)`
* `pair(bool, source_id) source_begin()`
* `pair(bool, source_id) source_next(last_source_id)`
* `string sizes()` - return sizes of LMDB databases
* `size_t size()` - return number of unique hashes in hash_data

### Settings
Hold hashdb settings.

* `settings_t()` - create a settings object with default values.

### Timestamp
* `timestamp_t()`
* `string stamp(text)`
### Support Functions

* `extern C char* version()` - Return the hashdb version.
* `pair(bool, string) create_hashdb(hashdb_dir, settings)` - Create a hash database given settings.  Return true and "" else false and reason for failure.
* `pair(bool, string) read_settings(hashdb_dir, settings&)` - Query settings else false and reason for failure.
* `print_enviornment(command_line_string, ostream&)` - print command and environment to output stream. - this interface may be removed.
* `import_recursive_dir(hashdb_dir, whitelist_dir, min_entropy, max_entropy, repository_name, import_path)` - import from path to hashdb
