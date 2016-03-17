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
* `<whitelist.hdb>` Hashes matching these whitelist hashes are be annotated as such in their `block_label` field.
* `<hashdb.hdb>` The hash database to import into.
* `<import directory>` The source path to recursively import block hashes from.

#### `import_tab [-r <repository name>] <hashdb.hdb> <tab.txt>`
* Currently, the format of `<tab.txt>` is: `<file hexdigest> <tab> <block hash> <tab> <block offset>` where `<block offset>` is the 256-byte block number, starting at 1.  Block 1 is at offset 0, block 1 is at offset 256, etc.  This format is lacking in that it does not allow expressing all hash and source fields supported by *hashdb*.  **NOTE:** We may consider upgrading this NSRL syntax to use more fields or replacing it with the JSON format supported by the `import_json` and `export_json` commands.

#### `import_json <hashdb.hdb> <hashdb.json>`
* `<hashdb.hdb>` The hash database to import into.
* `<hashdb.json>` The file to import from, in JSON format.  This file contains JSON lines, where each line provides source or hash data.  Please see [hashdb v3.0 JSON Data](hashdb v3.0 JSON Data) for information on the format of the JSON source and hash data.

#### `export_json <hashdb.hdb> <hashdb.json>`
* `<hashdb.hdb>` The hash database to export.
* `<hashdb.json>` The file to export to.  Please see [hashdb v3.0 JSON Data](hashdb v3.0 JSON Data) for information on the format of the JSON source and hash data.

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
#### `copy_unique <A.hdb> <B.hdb>`

### Scan
Scan for hashes and report matches.

#### `scan <hashdb.hdb> <hashes.txt>`
* `<hashdb.hdb>` The database to scan.
* `<hashes.txt>` The file containing hashes to scan for.

Lines in `<hashes.txt>` contain hashes to scan for, formatted as `<forensic path> <tab> <hexdigest>`.  Lines starting with `#` are allowed as comment lines and are forwarded to scan output to provide context.

When a hash match is found, the match is printed as `<forensic path> <tab> <hexdigest> <tab> <JSON text>`.
The JSON scan data is describe at [hashdb v3.0 JSON Data](hashdb v3.0 JSON Data).

#### `scan <hashdb.hdb> <hex block hash>`
* `<hashdb.hdb>` The database to scan.
* `<hex block hash>` The block hash hexdigest to scan for.

If the hash is found, `<JSON text>` will be printed as described above.

### Statistics
#### `size <hashdb.hdb>`
Displays sizes of the *hashdb* databases in JSON format, please see [hashdb v3.0 JSON Data](hashdb v3.0 JSON Data).

#### `sources <hashdb.hdb>`
Displays source information for all sources, please see [hashdb v3.0 JSON Data](hashdb v3.0 JSON Data).

#### `histogram <hashdb.hdb>`
Displays a histogram of hash frequency using JSON syntax.  The first line provides a summary.  The remaining lines show histogram information.
#### `duplicates <hashdb.hdb> <number>`
Shows every hash in the database that contains that number of duplicates in format `<hash hexdigest> <tab> <JSON text>`.  Please see [hashdb v3.0 JSON Data](hashdb v3.0 JSON Data) Scan Data for JSON syntax.

#### `hash table <hashdb.hdb> <hex file hash>`
Shows every hash in the database that belongs to the source file identified by `<hex file hash>`.  Please see [hashdb v3.0 JSON Data](hashdb v3.0 JSON Data) Scan Data for JSON syntax.

### Performance Analysis
#### `add random <hashdb.hdb> <count>`
Add `<count>` hashes to the given database.  Timing values are stored under `<hashdb.hdb>` in file `progress.json`. Please see [hashdb v3.0 JSON Data](hashdb v3.0 JSON Data) Timestamp Data for JSON syntax. 
#### `scan random <hashdb.hdb> <count>`
Scan for `<count>` hashes to the given database.  Timing values are stored under `<hashdb.hdb>` in file `progress.json`.  Please see [hashdb v3.0 JSON Data](hashdb v3.0 JSON Data) Timestamp Data for JSON syntax.