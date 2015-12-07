All metadata and information other than the original source files and generated parity blocks are stored in *records*.

Each record begins with a field that includes its type, which then allows for continued parsing of the record.

Every record (except for Zed padding records) has a unique identity.  The values for type/generation, subtype, instance, and partnumber, taken together, is the record's identity (it is the purpose of the instance field to number different otherwise-identical records).  Any duplication of a record is taken to be simply a redundant copy, which is one way to tolerate losses of blocks.

The `generation` is used for nested application of parN on its own records.  This structured information must itself tolerate losses to the same extent as the set of Source+Parity blocks, so the records may be used as source blocks for a nested application of this entire process.

Records, including records from other generations, can be in any order and shuffled together.  Multiple copies can be present, and that is the way to provide redundancy in the innermost generation.

It's possible to locate blocks that contain records without any original file information from the media, and sort through the entire collection to find records of interest and discover which kinds of records are present.  But for normal use as stored files, a soft [[organization and naming convention|block file naming convention]] is used.  This allows the program to quickly get the proper records for simple verification, or a remote client to download just the desired records easily.

## First Field

The first field in a record identifies the record type.  It also packs the generation number into the same field, which saves bytes over having it stored separately.

- type : 4 bits
- generation : as large as necessary, but 3 bits will allow the encoded value to fit in a single byte.

To form the complete field value, compute `generation*16+type`.  This is then stored as a uintV.

## record types

The record types are assigned the following values:

- 0 ⇒ [[Zed]]. Used for padding out the rest of a block.
- 1 ⇒ [[Alice]].  Identifies Source blocks and gives their hash check codes.
- 2 ⇒ [[Arnold]].  Identifies Parity blocks and gives their hash check codes.
- 3 ⇒ [[Betty]].  Maps Source blocks to files.
- 4 ⇒ [[Brian]].  Maps Parity blocks to files.
- 5 ⇒ [[Cathy]].  Provides extended information about Source files.
- 6 ⇒ [[Doc]].  Comments and file-set general information
- 7 ⇒ [[Vital]].  Primary information needed for the recovery algorithms
- 8 ⇒ reserved
- 9 ⇒ reserved
- 10 ⇒ reserved
- 11 ⇒ reserved
- 12 ⇒ reserved
- 13 ⇒ reserved
- 14 ⇒ reserved
- 15 ⇒ [[private use|private use records]].  This may be used by a specific implementation for its own extensions.  To allow compatibility with other implementations, standard records (other than the final Zed) should not be present after a private record in the same block.  Assume that a different implementation cannot read the record and cannot determine its length, so any other records in the block after this cannot be found.
