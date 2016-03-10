*hashdb* provides **C++** and **Python** interfaces for importing, scanning, and working with block hashes.

## Python
Install Python module `hashdb` to use the *hashdb* Python interfaces.

### Import
To import hash and source data, open an import manager, for example `manager = import_manager_t("hashdb.hdb", "create my DB")`.  Then use import functions to add data.
* `manager = import_manager_t(hashdb_dir, cmd)`
* `manager.insert_source_name(file_binary_hash, repository_name, filename)`
* `manager.insert_source_data(file_binary_hash, filesize, file_type, nonprobative_count)`
* `manager.insert_hash(binary_hash, file_binary_hash, file_offset, entropy, block_label)`
* `error_message = manager.insert_hash_json(json_hash_string` - Returns "" on success.
* `error_message = manager.insert_source_json(json_source_string)` - Returns "" on success.
* `data_sizes = manager.sizes()`
* `hash_size = manager.size_hashes()` - Returns the size of the hash store.
* `source_size = manager.size_sources()` - Returns the size of the source store.

### Scan
To scan for hashes, open a scan manager, for example `manager = scan_manager_t("hashdb.hdb")`.  Then use functions to find hash and source information.  Functions that return less information run faster than functions that return more.

* `scan_manager = scan_manager_t(hashdb_dir)`
* `expanded_text = scan_manager.find_expanded_hash(binary_hash)` - Find and return JSON text about the hash and its sources.  Hash and source information is not returned twice.  For example on a second hash match, the returned JSON will just be `{}`.
* `json_hash_string = scan_manager.find_hash_json(binary_hash)`
* `approximate_count = scan_manager.find_approximate_hash_count(binary_hash)` - This is the fastest scan function.  It returns an approximate source, offset pair count for the hash and can be wrong.
* `count = scan_manager.find_hash_count(binary_hash)` - Return the source, offset pair count for the hash.
* `json_source_string = scan_manager.find_source_json(file_binary_hash)`
* `first_binary_hash = scan_manager.first_hash()`
* `next_binary_hash = scan_manager.next_hash(binary_hash)`
* `first_file_binary_hash = scan_manager.first_source()`
* `file_binary_hash = scan_manager.next_source(file_binary_hash)`
* `db_sizes = scan_manager.sizes()` - Return sizes of internal data stores in JSON format.
* `size_hashes = scan_manager.size_hashes()` - Return the number of hash records in the database, which is typically more than the number of source, offset pairs in the database.
* `size_sources = scan_manager.size_sources()` - Return the number of sources in the database.

### Settings
Holds hashdb settings.

* `settings = settings_t()` - Obtain default settings.  Configurable setting parameters are: `settings_version`, `sector_size`, `block_size`, `max_source_offset_pairs`, `hash_prefix_bits`, `hash_suffix_bytes`.
* `settings_string = settings.settings_string()` - Return setting values in JSON format.

### Timestamp
Provide timestamp support.  If not useful, timestamp support may be removed in the future.
* `timestamp = timestamp_t()` - Create a timestamp object.
* `timestamp_string = stamp(text)` - Create a named timestamp and provide time and delta from the last stamp time.

### Support Functions
* `version = version()` - Return the hashdb version.
* `error_message = create_hashdb(hashdb_dir, settings)` - Create a hash database given settings.  Return "" else reason for failure.
* `error_message = read_settings(hashdb_dir, &settings)` - Query settings else false and reason for failure.
* `binary_string = hex_to_bin(hex_string)`
* `hex_string = bin_to_hex(binary_string)`
* **NOT AVAILABLE IN ALPHA:** `import_recursive_dir(hashdb_dir, whitelist_dir, min_entropy, max_entropy, repository_name, import_path)` - import from path to hashdb

##C++
To use C++ interfaces include interface file `hashdb.hpp` and link `libhashdb`.  hashdb interfaces use the `hashdb` namespace.  Interfaces can assert on unexpected error.  For more detail, please see *hashdb* header file `hashdb.hpp` at https://github.com/NPS-DEEP/hashdb/blob/new_hashdb_3.0/src_libhashdb/hashdb.hpp.

### Import
Import hashes.  Interfaces use lock for DB safety.  The destructor appends changes to change log.

* `import_manager_t(hashdb_dir, cmd)`
* `void insert_source_name(file_binary_hash, repository_name, filename)`
* `void insert_source_data(file_binary_hash, filesize, file_type, nonprobative_count)` - change if different
* `void insert_hash(binary_hash, file_binary_hash, file_offset, entropy, block_label)` - change if different
* `std::string insert_hash_json(json_hash_string)` - return error_message or "" for no error
* `std::string insert_source_json(json_source_string)` - return error_message or "" for no error
* `std::string sizes()` - return number of entries in LMDB databases
* `~import_manager_t()` - append changes to change log at `hashdb_dir/log.dat`

### Scan
Scan for hashes.  Provide read-only access to hash and source data stores.

* `scan_manager_t(hashdb_dir)`
* `std::string find_expanded_hash(binary_hash)` - find and return JSON text else "" on no match
* `bool find_hash(binary_hash, &entropy, &block_label, &source_offset_pairs_t)`
* `std::string find_hash_json(binary_hash)` - return json_hash_string else "" on no match
* `size_t find_approximate_hash_count(binary_hash)` - return approximate source, offset pair count for the hash, and can be wrong
* `size_t find_hash_count(binary_hash)` - return the source, offset pair count for the hash
* `bool find_source_data(file_binary_hash, &filesize, &file_type, &nonprobative_count)` - false on no source ID
* `bool find_source_names(file_binary_hash, &source_names_t)` - false on no source ID
* `std::string find_source_json(file_binary_hash)` - return json_source_string else "" on no match
* `std::string first_hash()`
* `std::string next_hash(binary_hash)`
* `std::string first_source()`
* `std::string next_source(file_binary_hash)`
* `string sizes()` - return number of entries in LMDB databases
* `size_t size_hashes()` - return number of hash records in the database, which is typically more than the number of source, offset pairs in the database
* `size_t size_sources()` - return number of sources

### Settings
Hold hashdb settings.

* `settings_t()` - create a settings object with default values.
* `std::string settings_string()` - Return setting values in JSON format.

### Timestamp
Provide timestamp support.  If not useful, timestamp support may be removed in the future.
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













Import hashes.  Interfaces use lock for DB safety.  The destructor appends changes to change log.
#### import_manager_t(hashdb_dir, cmd)
Create a manager for importing hash and source information.  For example `manager = import_manager_t("hashdb.hdb", "create my DB")`.
#### insert_source_name(file_binary_hash, repository_name, filename)
Provide a repository name and filename for a source.  For example `manager.insert_source_name(file_binary_hash, "group A", "picture.jpg)"`.
#### void insert_source_data(file_binary_hash, filesize, file_type, nonprobative_count)

 - change if different
