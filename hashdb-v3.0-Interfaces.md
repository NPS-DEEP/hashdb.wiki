## *hashdb* Tool
The *hashdb* Tool supports the following commands, organized by category:
### New Database
Create a new *hashdb* database.

`create [-b <block size>] [-s <sector size>] [-m <max ID offset pairs>] [-t <hash prefix bits:hash suffix bytes>] <hashdb.hdb>`
* `block size` The data size hashed, in bytes, typically 256.
* `sector size` The number of bytes to increment along when scanning or importing, typically 256.
* `max ID offset pairs` The maximum number of source references to store for a given hash.  A reference indicates the source ID and the file offset into the source where the hash is located.
* `hash prefix bits:hash suffix bytes` An optimization for minimizing scan lookup time and the size of the lookup data store.
* `<hashdb.hdb>` The new block hash database to create.

### Import/Export
Import and export *hashdb* data.

`import [-r <repository name>] [-w <whitelist.hdb>] <hashdb.hdb> <import directory>`
* `repository name` A repository name for uniquely distinguishing this import group.
* `<whitelist.hdb>` Hashes matching whitelist hashes will be annotated as such in their low-entropy label.
* `<hashdb.hdb>` The hash database to import into.
* `<import directory>` The source path to recursively import block hashes from.

`import_tab [-r <repository name>] <hashdb.hdb> <tab.txt>`
* Currently, the format of `<tab.txt>` is: `<file hexdigest> <tab> <block hash> <tab> <block offset>` where `<block offset>` is the 256-byte block number, starting at 1.  Block 1 is at offset 0, block 1 is at offset 256, etc.  This format is lacking in that it does not allow expressing all hash and source fields supported by *hashdb*.

`import_json <hashdb.hdb> <hashdb.json>`
* `<hashdb.hdb>` The hash database to import into.
* `<hashdb.json>` The file to export to, in JSON format.  This file contains three types of JSON lines, where each line will provide one of three types of *hashdb* information:
  * Block hash data: `{"block_hash":"a7df...", "file_hash":"b9e7...", "file_offset":4096, "low_entropy_label":"W", "entropy":8, "block_label":"txt"}`
    * `block_hash` A block hash hexdigest.
    * `file_hash` The hexdigest of the source file containing the block hash.
    * `file_offset` The offset, in bytes, into the source file where the block hash is calculated.
    * `low_entropy_label` A label indicating zero or more ways the block may be considered as having low entropy.  Low entropy may be determined by evaluating byte patterns in the block or by the block hash matching a whitelist database.
    * `entropy` The calculated entropy, scaled between 0 and 100, using an entropy calculation **TO BE DETERMINED**.
  * Source data: `{"file_hash":"b9e7...", "filesize":8000, "file_type":"exe", "low_entropy_count":4}`
    * `file_hash` The hexdigest of the source file containing the block hash.
    * `filesize` The size, in bytes, of the source file.
    * `file_type` A classification of what type of file the source file is.
    * `low_entropy_count` The number of blocks in the source that are considered to be of low entropy.  Although the user provides this value, it may be desirable to use the count of low entropy labels generated during import.
  * Source name: `{"file_hash":"b9e7...", "repository_name":"repository1", "filename":"filename1.dat"}`
    * `file_hash` The hexdigest of the source file containing the block hash.
    * `repository name` A repository name for uniquely distinguishing this import group.
    * `filename` The file path to the file with this file hash.

`export_json <hashdb.hdb> <hashdb.json>`

Export the database to the file.  Please see `import_json` for details.