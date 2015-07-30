
The `page-size` is a fundamental unit of storage with alignment.  By using a page-size that matches the storage media, you will get a block of data stored in one media sector, which contains a description of what the block contains and a hash code to ensure correctness.  If you are recovering data from the media without information about the original file structure, you can simply take all the sectors, look for valid hash values, and reliably have all the information.

A page-size that matches the architecture's memory page can also allow implementations to be especially efficient, by using memory mapped files for example.

A `block` is actually some multiple of the page-size.  You can reduce overhead by using a larger block.  If the file system uses an allocation cluster size that's larger than a sector, you can have the same recovery benefit by using the cluster size for self-contained units.  If you ensure that files are stored continuously on the media, then you don't need every cluster to be self describing, and can positively recover any run of data that's known to be contiguous.

The source material (files to be protected) are unchanged on the media.  The original files are present in the normal way, readable without any special mechanism.  This means that `source` data does not contain embedded metadata, but is logically treated as a sequence of blocks that contain only source data.  The description and hash-check of the source blocks are stored externally, in records contained in metadata blocks.

Likewise, the generated `parity` blocks match the source blocks in size, and need to be written with proper alignment.  So metadata is not mixed with the parity data either, and just like the source files the parity files are just logically a sequence of blocks containing only the parity data itself.  Information describing each parity block is stored separately, in records in metadata blocks.

The metadata blocks *are* structured.  Each is self-contained and can be recognized for what it contains and checked for correctness.  See the [[metadata block description]] page.