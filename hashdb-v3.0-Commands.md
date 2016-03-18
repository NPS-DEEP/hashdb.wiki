The *hashdb* Tool supports various commands for working with block hash data.  *hashdb* commands and parameters are shown below.  A quick reference sheet is also available [here](http://digitalcorpora.org/downloads/hashdb/experimental/hashdb_quick_reference.pdf).

### New Database
Create a new *hashdb* database.

#### `create [-b <block size>] [-s <sector size>] [-m <max ID offset pairs>] [-t <hash prefix bits:hash suffix bytes>] <hashdb.hdb>`
* `<block size>`, `<sector size>`, `<max ID offset pairs>`, and `<hash prefix bits:hash suffix bytes>` Please see [hashdb v3.0 Configuration Settings](hashdb v3.0 Configuration Settings).

* `<hashdb.hdb>` The new block hash database to create.

### Import/Export
Import and export *hashdb* data.

#### `import_dir [-r <repository name>] [-w <whitelist.hdb>] <hashdb.hdb> <import directory>`

**NOTE: The `import_dir` command will not be available until Beta.**

* `<repository name>` A repository name for uniquely distinguishing this import group.
* `<whitelist.hdb>` Hashes matching these whitelist hashes are be annotated as such in their `block_label` field.
* `<hashdb.hdb>` The hash database to import into.
* `<import directory>` The source path to recursively import block hashes from.



#### `import_tab [-r <repository name>] <hashdb.hdb> <tab.txt>`
* Currently, the format of `<tab.txt>` is: `<file hexdigest> <tab> <block hash> <tab> <block offset>` where `<block offset>` is the 256-byte block number, starting at 1.  Block 1 is at offset 0, block 1 is at offset 256, etc.  This format is lacking in that it does not allow expressing all hash and source fields supported by *hashdb*.  **NOTE:** We may consider upgrading this NSRL syntax to use more fields or replacing it with the JSON format supported by the `import_json` and `export_json` commands.

#### `import <hashdb.hdb> <hashdb.json>`
* `<hashdb.hdb>` The hash database to import into.
* `<hashdb.json>` The file to import from, in JSON format.  This file contains JSON lines, where each line provides source or hash data.  Please see [hashdb v3.0 JSON Data](hashdb v3.0 JSON Data) for information on the format of the JSON source and hash data.

#### `export <hashdb.hdb> <hashdb.json>`
* `<hashdb.hdb>` The hash database to export.
* `<hashdb.json>` The file to export to.  Please see [hashdb v3.0 JSON Data](hashdb v3.0 JSON Data) for information on the format of the JSON source and hash data.

#### `import_dir [-r <repository name>] [-w <whitelist.hdb>] <hashdb.hdb> <import directory>`

**NOTE: The `import_dir` command will not be available until Beta.**

* `<repository name>` A repository name for uniquely distinguishing this import group.
* `<whitelist.hdb>` Hashes matching these whitelist hashes are be annotated as such in their `block_label` field.
* `<hashdb.hdb>` The hash database to import into.
* `<import directory>` The source path to recursively import block hashes from.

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

Lines in `<hashes.txt>` contain hashes to scan for, formatted as `<forensic path> <tab> <hexdigest>`.  Lines starting with `#` are comment lines and are forwarded to scan output to provide context.

When a hash match is found, the match is printed as `<forensic path> <tab> <hexdigest> <tab> <JSON text>`.
The JSON scan data is describe at [hashdb v3.0 JSON Data](hashdb v3.0 JSON Data).

#### `scan <hashdb.hdb> <hex block hash>`
* `<hashdb.hdb>` The database to scan.
* `<hex block hash>` The block hash hexdigest to scan for.

When a hash match is found, the match is printed as `<forensic path> <tab> <hexdigest> <tab> <JSON text>`.
The JSON scan data is describe at [hashdb v3.0 JSON Data](hashdb v3.0 JSON Data).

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