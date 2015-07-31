The algorithm for redundancy via Parity blocks only cares about Blocks, not files.  In the normal case where file information is present, it is efficient to know where to find each source block within the set of files.  For the case of entire missing files or truncated files, it is necessary to know where to put the re-generated source blocks!

In the advanced case of media recovery, where you have only the unlabeled source blocks scraped from the media, the Betty records allows you to put them together into the correct files and generate a recovered file set, which is handy even when all original source blocks are found without error.

The Betty records maps each ranges of assigned source block numbers (ASNs) to actual file names.  It also indicates when files need padding to bring them 