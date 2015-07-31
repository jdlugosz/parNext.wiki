The algorithm for redundancy via Parity blocks only cares about Blocks, not files.  In the normal case where file information is present, it is efficient to know where to find each source block within the set of files.  For the case of entire missing files or truncated files, it is necessary to know where to put the re-generated source blocks!

In the advanced case of media recovery, where you have only the unlabeled source blocks scraped from the media, the Betty records allows you to put them together into the correct files and generate a recovered file set, which is handy even when all original source blocks are found without error.

The Betty records maps file numbers (short values used by Alice and Cathy records) to actual file names.  It also gives a whole-file hash for each file, so the files may easily be checked for correctness using only the Betty records and the source files.  Finally, it gives information needed to number all the source blocks and combine short blocks.

The content of the Betty record is considered a pseudo-document.  The document is structured as given below, but it is not stored directly following the record header.  Instead, it is compressed and the compressed data stream is fragmented as needed to fit into any number of Betty record parts.

Besides the fact that lists of file names are easily compressible, it is necessary to have fragmentation as an external step because file paths are arbitrary and we can't guarantee that even one line of information would fit into a block!

.....
