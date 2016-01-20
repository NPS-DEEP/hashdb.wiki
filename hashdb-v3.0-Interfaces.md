## *hashdb* Tool
### New Database
`create [-b <block size>] [-s <sector size>] [-m <max ID offset pairs>] [-t <hash prefix bits:hash suffix bytes>] <hashdb.hdb>`
Create a new *hashdb* database.

* `block size` is the data size hashed, in bytes, typically 256.
* `sector size` is the number of bytes to increment along when scanning or importing, typically 256.
* `max ID offset pairs` is the maximum number of source references to store for a given hash.  A reference indicates the source ID and the file offset into the source where the hash is located.
* `hash prefix bits:hash suffix bytes` is an optimization for minimizing scan lookup time and the size of the lookup data store.
* `<hashdb.hdb>` The new block hash database to create.

### Import
`import [-r <repository name>] [-w <whitelist.hdb>] <hashdb.hdb> <import directory>`
Import block hashes and source information into the *hashdb* database.
* `repository