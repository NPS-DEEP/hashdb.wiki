Several of the hashdb interfaces transfer data encoded in JSON format.  These encodings are described here.

### Source Data
Source data defines information about a source.  It is used when importing or exporting information about a source and is identified by the file hash of the source.  For example:

    {
      "file_hash":"b9e7...",
      "filesize":8000,
      "file_type":"exe",
      "nonprobative_count":4,
      "name_pairs":["repository1","filename1","repo2","f2"]
    }

Fields are:

* `file_hash` The hexdigest of the source file containing the block hash.
* `filesize` The size, in bytes, of the source file.
* `file_type` A classification of what type of file the source file is.
* `nonprobative_count` The number of blocks in the source that are considered to be nonprobative.
* `name_pairs` An array of source name, filename pairs associated with this source.

### Block Hash Data
Block hash data defines information relating to one block hash.  It is used when importing or exporting information about a hash and is identified by the hash value of the block.  For example:

    {
      "block_hash":"a7df...",
      "entropy":8,
      "block_label":"W",
      "source_offset_pairs":["b9e7...", 4096]
    }

Fields are:

* `block_hash` A block hash hexdigest.
* `entropy` The calculated entropy, scaled between 0 and 100, using an entropy calculation **TO BE DETERMINED**.  
* `block_label` A label describing the type of data within the block.  The block label may include information that it matched a whitelist database during import.  The `entropy` and `block_label` fields may be used together to estimate that a block might be nonprobative.
* `source_offset_pairs` An array of source file hash, source file offset pairs associated with this block hash.

### Scan Data
Scan data provides hash and source information relating to a matched block hash.  For example:

    {
      "entropy": 8,
      "block_label": "W",
      "source_list_id": 57,
      "sources": [{
        "file_hash": "f7035a...",
        "filesize": 800,
        "file_type": "exe",
        "nonprobative_count": 2,
        "name_pairs": ["repository1", "filename1", "repo2", "f2"]
      }],
      "source_offset_pairs": ["f7035a...", 0, "f7035a...", 512]
    }

Fields are:

* `entropy` The calculated entropy integer, scale and algorithm TBD.
* `block_label` A label describing the type of data within the block.
* `source_list_id` The source list ID which is a CRC of the associated source file hashes associated with the block hash.
* `sources` An array of source data for each source matching the hash, consiting of:
  * `file_hash` The hexdigest of the source file containing the block hash.
  * `filesize` The size, in bytes, of the source file.
  * `file_type` A classification of what type of file the source file is.
  * `nonprobative_count` The number of blocks in the source that are considered to be nonprobative.
  * `name_pairs` An array of repository name, filename pairs associated with this source.
* `source_offset_pairs` An array of the source file hash, source file offset pairs associated with this block hash.

To conserve space, *hashdb* internally caches matched hashes and sources and does not reprint hash and source information previously printed.  If source information has already been shown, the sources portion will be empty and will appear as `"sources":[]`.  If a hash has already been matched, only `[]` will be returned.

### Sizes
*hashdb* provides sizes of its internal data structures in JSON format.  The size of the `source_id_store` indicates the number of sources.  The size of the `hash_store` is greater than or equal to the number of hashes stored, and is not exact because of how data is stored.  Although for internal use, these fields can give some sense of the size of a *hashdb* database.  For example:

    {
      "hash_data_store":0,
      "hash_store":0,
      "source_data_store":0,
      "source_id_store":0,
      "source_name_store":0
    }

### Timing Data
*hashdb* provides timing data in JSON format for use with timing analysis.  Python scripts may use this output to produce performance plots.  Here is an example timestamp:

    {"name":"begin","delta":"0.000396","total":"0.000396"}

Fields are:

* `name` The name of the timestamp.
* `delta` The delta time since the previous timestamp.  In this example, the delta is from the time the timestamping started.
* `total` The total time since timestamping started.
