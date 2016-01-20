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

### Import
Import block hashes and source information into the *hashdb* database.

`import [-r <repository name>] [-w <whitelist.hdb>] <hashdb.hdb> <import directory>`
* `repository name` A repository name for uniquely distinguishing this import group.
* `<whitelist.hdb>` Hashes matching whitelist hashes will be annotated as such in their low-entropy label.
* `<hashdb.hdb>` The hash database to import into.
* `<import directory>` The source path to recursively import block hashes from.

`import_tab [-r <repository name>] <hashdb.hdb> <tab.txt>`

* Currently, the format of `<tab.txt>` is: `<file hexdigest> <tab> <block hash> <tab> <block offset>` where `<block offset>` is the 256-byte block number, starting at 1.  Block 1 is at offset 0, block 1 is at offset 256, etc.  This format is lacking in that it does not allow expressing all hash and source fields supported by *hashdb*.

