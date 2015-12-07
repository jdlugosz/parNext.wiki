#Keeping families together#

There is a use/reference problem with media recovery.  What if files contain blocks that *just happen* to have correct block identification and hash codes?  That is unlikely to be by chance but could occur if a Source file were an archive of files from another ParN file set.

More seriously, if scanning media sectors you will find deleted files and (for some file systems) old versions.  You can also very well have more than one ParN file set on a single volume!

To identify these cases and at the very least keep the blocks from the right file set together, the hash should have a key of some kind.  

#ID Code#

To provide for the above features, without increasing the size of the overhead on every metadata block, an ID Code is XORed with the hash of the block and stored in one field.

A random key for this usage of ParN (this file set) is stored in a [[Vital]] record.  The code that verifies that a raw block is in fact a ParN metadata block will compute the hash *and* XOR the ID Code afterwards.  A block that is in fact ParN metadata but for a different file set (whether deleted, obsolete, contained as a source file, or simply another file set on the same media) will thus not check.

Note that it is not needed for the hash codes computed for Source and Parity blocks (and noted in Alice and Arnold records).  This step is part of the definition of Metadata blocks; those that contain a block descriptor header and its own hash within the block.

