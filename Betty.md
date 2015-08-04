The algorithm for redundancy via Parity blocks only cares about Blocks, not files.  In the normal case where file information is present, it is efficient to know where to find each source block within the set of files.  For the case of entire missing files or truncated files, it is necessary to know where to put the re-generated source blocks!

In the advanced case of media recovery, where you have only the unlabeled source blocks scraped from the media, the Betty records allows you to put them together into the correct files and generate a recovered file set, which is handy even when all original source blocks are found without error.

The Betty records maps file numbers (short values used by Alice and Cathy records) to actual file names.  It also gives a whole-file hash for each file, so the files may easily be checked for correctness using only the Betty records and the source files.  Finally, it gives information needed to number all the source blocks and combine short blocks.

The content of the Betty record is considered a pseudo-document.  The document is structured as given below, but it is not stored directly following the record header.  Instead, it is compressed and the compressed data stream is fragmented as needed to fit into any number of Betty record parts.

Besides the fact that lists of file names are easily compressible, it is necessary to have fragmentation as an external step because file paths are arbitrary and we can't guarantee that even one line of information would fit into a block!

A Betty record describes *some* of the source files.  It is legal to have multiple Betty records with different instance numbers, with distinct file numbers described in each.

Each Betty record has the following format:

- Type/Generation : uintV — type "Betty" is 3, generation is 0 for actual source files.
- instance : uintV — each Alice record is numbered.
- partnumber : uintV — the content (described below) is chopped up arbitrarily to fit into as many records as needed.  The parts are numbered consecutively starting with 0.
- fragment of content

In the case of partnumber 0, there is further:

- source hash descriptor — the hash check descriptor for the total file hash field.
- last-partnumber : uintV — The part number of the last part. That is, the number of parts minus one (the value zero would be unused if this were simply the number of parts, and that wastes a one-byte code).
- [[compression]] : uintV — specifies how the pseudo-document is compressed.

## entries

Each entry contains:

- source file number: uintV — The assigned number.
- file size : uintV — the file size in bytes.
- total file hash : the size indicated by the source hash descriptor field.
- file name : Nul-terminated UTF-8 string. May contain [[substitution codes]].

The entries each have their number explicitly stated, rather than listing all the file names with implied consecutive numbers.  This is to allow you to assign the numbers arbitrarily (to control block cohorts) but sort the entires to provide for efficient compression (put similar names together).

### total file hash

This is a hash of the individual block hashes, _not_ a hash of the file.  If the source hash descriptor is the same as that used by the Alice records, you can simply hash together the values already prepared for the blocks and not need another pass (which is hostile to parallelization).
