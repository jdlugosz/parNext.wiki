# TO DO

There is a use/reference problem with media recovery.  What if files contain blocks that *just happen* to have correct block identification and hash codes?  That is unlikely to be by chance but could occur if a Source file were an archive of files from another ParN file set.

More seriously, if scanning media sectors you will find deleted files and (for some file systems) old versions.  You can also very well have more than one ParN file set on a single volume!

To identify these cases and at the very least keep the blocks from the right file set together, the hash should have a key of some kind.  


***
Include a random key in the Vital records.

The hash checks for metadata blocks should specify that this key be used.  Don't use as an initialization vector; use a simple XOR after the hash, so it *can* be recovered empirically.  Mandate in metadata block checks, separate from hash definition.

Note that it is not needed for the hash codes computed for Source and Parity blocks (and noted in Alice and Arnold records).

