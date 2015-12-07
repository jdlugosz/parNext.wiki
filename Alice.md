The Alice records provide the hash check codes for Source blocks, and also describes which source blocks, in order, make up one source file.  The record also indicates when a source block is shorter than the full block size, as can happen with the last block in a source file.

Generally, an Alice record lists a bunch of hash codes.

- Type/Generation : uintV — type "Alice" is 1, generation is 0 for actual source files.
- instance : uintV — each Alice record is numbered.
- block descriptor of the Source blocks being augmented here.  This may be different than the block size used for the block containing this record, but all source blocks and parity blocks (of the same generation) must be the same size.
- hash check descriptor of the Source blocks.  This may be different than the hash used on the block containing this record.
- source file number: uintV — The assigned number for which source file this is for.
- starting block number : uintV — A file may need multiple Alice records, so this shows where it left off.
- block count : uintV — How many hash codes are listed in this record.
- pad-last : uintV — The *last* source block described in this record can be shorter than a full block size.  The amount by which it is short is given here.  This is used for the last block in a file.  If the file happens to be an exact multiple of the block size, than this value is zero.  Otherwise, it's how many zero bytes are implicitly added to make it a full block.  See note below on short source blocks.
- hash code values.  This is an array of (block count) with each value being the size indicated by the source hash descriptor field.

## General notes on usage

Each Alice record is limited by the number of hash values that will fit within the record region of one metadata block.  For example, with 4K blocks and 8-byte hashes, you have the block's own hash of 8 bytes, 2 bytes of overhead for the block and 7 for this record, so you can list 510 hashes and fill out the block with a 7-byte Zed record.

If a source file is larger than 510 blocks (2,088,960 bytes) then you would create one Alice record as:  type/gen=Alice/0, instance=0, source-block-descriptor=4 (4K blocks), source-hash-descriptor=0x16 (8 bytes from SHA-256), file-number=0, first-block=0, block-Count=510, pad-last=0, &hellip;
since the last block listed in this set is still in the middle of the first source file, it is not shorted.  Then, 510 8-byte hash values are listed, to fill out the record.

Then another Alice record is produced with instance=1, file-number=0 (again), first-block=510, etc. to continue this source file.

## note on short blocks

Consider the case of recovering media without original source file information.  Every sector from the media that does not appear to be a metadata block should be matched to an entry in an Alice or Arnold record, which identifies the block.  

Consider the case if a short block were hashed with (only) the actual contents, which is less than a full block:  any un-identified block would have to be hashed repeatedly with different amounts truncated in order to find a match to a short block hash, by trial and error.  Even if we ensure that any partial block will have zeros in the unused beyond-the-file area, if the block happened to end in a string of zeros, it is not known if they are really there and should be included in the hash.  You could have a file end in *some* zero bytes but then have more zero bytes fill out the sector.

To improve upon this, every Alice block is always hashed with the same exact block length.  A short block has zeros appended to fill out the block.

Even if the files are not normally guaranteed by the operating system that wrote them to have zeros filled in the last sector, media can be prepared to explicitly do this by writing a full sector (including explicit zeros) and then setting the shorter file size.  This can be made part of the implementation on systems that don't normally do this automatically, or an optional part of a media preparation mode if you want to not write to source files by default.

## blocks

The Alice records give the hash codes for the blocks in the source files, including shorted blocks at the ends of files, without worrying about how the files may be packed into blocks for the Parity algorithms.  That is, the source file blocks here are *not* the ASN blocks.

## multiple hash codes

You may have multiple Alice records for the same blocks in the same source files, which allows you to give different hashes.  For example, you can have one use a hash descriptor code h=1,p=3 (SHA-256, 8 bytes) and a second Alice record that uses an implementation-specific extension or a code defined in a future version and not known to older implementations.  The program can use the first if it doesn't understand the second, presuming the second is given because it's better for some reason.

An additional hash might use a key to prevent deliberate tampering, provide a “rolling hash” for recovering block boundaries from a transmission stream as opposed to block-formatted media.  These future-defined features will want the other hash codes, and different kinds of recovery or validity checking may use different records.

Every Alice record in a generation must have a unique identification number.  However, multiple distinct records can specify the same Source file number (and cover all the blocks in the file) but use different hash check descriptors.

Note though that you shouldn't switch hash check descriptors in the middle of one covering.  You must cover the entire source file with a consistent range of records.  All Alice records (in the same generation) referring to the same Source file number and hash check descriptor must form a coherent set that exactly cover that source file.  For example, if one Alice record had source file number 0 and described blocks 0 through 250 inclusive, the implementation would expect to find another record for file number 0 that began with block 251.

It's legal for different Alice record sets for different hash check descriptors to use different source block descriptors: this may be *why* there are multiple sets.  The restriction on all Source and Parity blocks being the same size refers to those records actually used in an operation.  An additional set of Alice records used only to find boundaries for desyncronized streams, for example, will not affect the operation that recovers Source blocks from Parity Blocks.