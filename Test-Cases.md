# Notes for things to test

### Single (small) file
The source file set consists only of one file which is smaller than the block size.

What's the point?  One parity block is no different than a duplicate copy.  Using straight duplication is possible, and generating the verification records can be the interesting thing here.

Note that with generational recursion, this might be the case for the innermost application.  The idea has been to use plain duplication for that case, and that is naturally possible for metadata.  For the source file set, there could be a dummy ECC algorithm that just makes straight copies.