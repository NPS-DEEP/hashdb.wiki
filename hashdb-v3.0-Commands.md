The *hashdb* Tool supports various commands for working with block hash data:
### New Database
Create a new *hashdb* database.

#### `create [-b <block size>] [-s <sector size>] [-m <max ID offset pairs>] [-t <hash prefix bits:hash suffix bytes>] <hashdb.hdb>`
* `<block size>` The data size hashed, in bytes, default 256.
* `<sector size>` The number of bytes to increment when scanning or importing, default 256.
* `<max ID offset pairs>` The maximum number of source ID and file offset pairs to store for a given hash, default 100,000.  Each pair identifies a location in a source where this hash is located.
* `<hash prefix bits:hash suffix bytes>` An optimization to minimize scan lookup time and the size of the lookup data store, default 28:3.  The optimized hash store is dense and fast, but can have false positives.  False positives waste time as hashdb reads the slower hash data store and discovers that they are false.
  * `hash prefix bits` is the number of bits of the hash prefix to use as the key in the store.  The idea is to select a value given the size of the database so that the average number of hashes with this prefix is slightly greater than 0, for example 20.  For example if you expect 5 billion hashes, you might select 28 because (5 billion)/(2^28)=18.6, which is near 20.
  * `hash suffix bytes` is the number of bytes of the hash suffix to store in the set of values of hash suffixes for this hash key.  The idea is to store as few bytes as possible while minimizing false positives.  For example if you expect 5 billion hashes, you might select 3 bytes because (5 billion / (2^((28 prefix bits) + 8*(3 suffix bytes)))) = 5 billion / 2^52 = 0.00011% false positive rate, about 1 in 1 million.
* `<hashdb.hdb>` The new block hash database to create.

### Import/Export
Import and export *hashdb* data.

#### `import [-r <repository name>] [-w <whitelist.hdb>] <hashdb.hdb> <import directory>`
* `<repository name>` A repository name for uniquely distinguishing this import group.
* `<whitelist.hdb>` Hashes matching these whitelist hashes are be annotated as such in their `low_entropy_label` field.
* `<hashdb.hdb>` The hash database to import into.
* `<import directory>` The source path to recursively import block hashes from.

#### `import_tab [-r <repository name>] <hashdb.hdb> <tab.txt>`
* Currently, the format of `<tab.txt>` is: `<file hexdigest> <tab> <block hash> <tab> <block offset>` where `<block offset>` is the 256-byte block number, starting at 1.  Block 1 is at offset 0, block 1 is at offset 256, etc.  This format is lacking in that it does not allow expressing all hash and source fields supported by *hashdb*.  **NOTE:** We may consider upgrading this NSRL syntax to use more fields or replacing it with the JSON format supported by the `import_json` and `export_json` commands.

#### `import_json <hashdb.hdb> <hashdb.json>`
* `<hashdb.hdb>` The hash database to import into.
* `<hashdb.json>` The file to import from, in JSON format.  This file contains JSON lines, where each line provides one of three types of *hashdb* information:
  * Block hash data.  This data defines information relating to one block hash.  For example `{"block_hash":"a7df...", "file_hash":"b9e7...", "file_offset":4096, "low_entropy_label":"W", "entropy":8, "block_label":"txt"}`.  Fields are:
    * `block_hash` A block hash hexdigest.
    * `file_hash` The hexdigest of the source file containing the block hash.
    * `file_offset` The offset, in bytes, into the source file where the block hash is calculated.
    * `low_entropy_label` A label indicating zero or more ways the block may be considered as having low entropy.  Low entropy may be determined by evaluating byte patterns in the block or by the block hash matching a whitelist database.
    * `entropy` The calculated entropy, scaled between 0 and 100, using an entropy calculation **TO BE DETERMINED**.
  * Source data.  This data defines information about a source.  For example `{"file_hash":"b9e7...", "filesize":8000, "file_type":"exe", "low_entropy_count":4}`.  Fields are:
    * `file_hash` The hexdigest of the source file containing the block hash.
    * `filesize` The size, in bytes, of the source file.
    * `file_type` A classification of what type of file the source file is.
    * `low_entropy_count` The number of blocks in the source that are considered to be of low entropy.  Although the user provides this value, it may be desirable to use the count of low entropy labels generated during import.
  * Source name.  This data defines the repository name and filename of a source.  For example `{"file_hash":"b9e7...", "repository_name":"repository1", "filename":"filename1.dat"}`.  Fields are:
    * `file_hash` The hexdigest of the source file containing the block hash.
    * `repository_name` A repository name for uniquely distinguishing this import group.
    * `filename` The file path to the file with this file hash.

#### `export_json <hashdb.hdb> <hashdb.json>`
* `<hashdb.hdb>` The hash database to export.
* `<hashdb.json>` The file to export to.

Please see `import_json` for JSON syntax.

### Database Manipulation
These commands add hash and source information to a target database based on conditions.
#### `add <A.hdb> <B.hdb>`
#### `add multiple <A.hdb> <B.hdb> ... <C.hdb>`
#### `add repository <A.hdb> <B.hdb> <repository name>`
#### `intersect <A.hdb> <B.hdb> <C.hdb>`
#### `intersect hash <A.hdb> <B.hdb> <C.hdb>`
#### `subtract <A.hdb> <B.hdb> <C.hdb>`
#### `subtract hash <A.hdb> <B.hdb> <C.hdb>`
#### `subtract repository <A.hdb> <B.hdb> <repository name>`
#### `deduplicate <A.hdb> <B.hdb>`

### Scan
Scan for hashes and report matches.

#### `scan <hashdb.hdb> <hashes.txt>`
* `<hashdb.hdb>` The database to scan.
* `<hashes.txt>` The file containing hashes to scan for.

Lines in `<hashes.txt>` contain hashes to scan for, formatted as `<forensic path> <tab> <hexdigest>`.  Lines starting with `#` are allowed as comment lines and are forwarded to scan output to provide context.

When a hash match is found, the match is printed as `<forensic path> <tab> <hexdigest> <tab> <JSON text>`.
Here is an example of `<JSON text>`:

`[{"source_list_id":57}, {"sources":[{"file_hash":f7035a...", "source_id":1, "filesize":800, "file_type":"exe", "low_entropy_count":8, "names":[{"repository_name":"repository1", "filename":"filename1"}]}]}, {"id_offset_pairs":[1,0,1,65536]}]`

The JSON text consists of:
  * `source_list_id` The source list ID which is a CRC of the source IDs associated with the hash.
  * `sources` An array of source data for each source matching the hash, consiting of:
    * `file_hash` The hexdigest of the source file containing the block hash.
    * `source_id` An internal ID assigned to the source file containing the block hash.
    * `filesize` The size, in bytes, of the source file.
    * `file_type` A classification of what type of file the source file is.
    * `low_entropy_count` The number of blocks in the source that are considered to be of low entropy.
    * `names` An array of source names associated with this source, where a name consists of:
      * `repository_name` A repository name for uniquely distinguishing this import group.
      * `filename` The file path to the file with this file hash.
  * `id_offset_pairs` An array of the source ID, source file offset pairs associated with this block hash.

To conserve space, *hashdb* internally caches matched hashes and source IDs and does not reprint hash and source information previously printed.  If source information has already been shown, the sources portion will be empty and will appear as `{"sources":[]}`.  If a hash has already been matched, the whole `<JSON text>` output will be empty and will appear as `[]`.

#### `scan <hashdb.hdb> <hex block hash>`
* `<hashdb.hdb>` The database to scan.
* `<hex block hash>` The block hash hexdigest to scan for.

If the hash is found, `<JSON text>` will be printed as described above.

### Statistics
#### `size <hashdb.hdb>`
Displays sizes of the *hashdb* databases, for example `{"hash_data_store":0, "hash_store":0, "source_data_store":0, "source_id_store":0, "source_name_store":0}`.  The number of unique hashes stored is in `hash_data_store`.
#### `sources <hashdb.hdb>`
Displays source information for all sources, for example `{"file_hash":f7035a...", "source_id":1, "filesize":800, "file_type":"exe", "low_entropy_count":8, "names":[{"repository_name":"repository1", "filename":"filename1"}]}`, plese see the `sources` portion of `<JSON text>` shown above.
#### `histogram <hashdb.hdb>`
Displays a histogram of hash frequency using JSON syntax.  The first line provides a summary.  The remaining lines show histogram information.
#### `duplicates <hashdb.hdb> <number>`
Shows every hash in the database that contains that number of duplicates in format `<hash hexdigest> <tab> <JSON text>`.  Please see above for format of `<JSON text>`.
#### `hash table <hashdb.hdb> <hex file hash>`
Shows every hash in the database that belongs to the source file identified by `<hex file hash>`.  Please see above for format of `<JSON text>`.

### Performance Analysis
#### `add random <hashdb.hdb> <count>`
Add `<count>` hashes to the given database.  Timing values are stored under `<hashdb.hdb>` in file `progress.json`.
#### `scan random <hashdb.hdb> <count>`
Scan for `<count>` hashes to the given database.  Timing values are stored under `<hashdb.hdb>` in file `progress.json`.