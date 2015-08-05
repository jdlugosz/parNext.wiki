To edit in:  Source locations, sub-set/master-set information (does that go here? AFTER fleshing out the feature itself).

***


This contains non-critical information that can be useful for media recovery, documents the tools and parameters used to create the data set, and declares extensions used.

- Type/Generation : uintV — type "Doc" is 6, generation is 0.  It does not seem useful to have different generations of records for this type.
- subtype : uintV
- (instance : uintV) — present for subtypes having an odd number.  Those with even numbers cannot be repeated so don't need instance numbers.

## subtype

- 1 ⇒ Disk-Search Key
- 2 ⇒ Media Information
- 4 ⇒ Maker Information
- 6 ⇒ Data Set Inventory
- 8 ⇒ Notes (free form text)

These are all encoded as nul-terminated UTF-8 text, and are not compressed.  The plain text can be found by searching through sectors in a media recovery, if necessary.

It is suggested that the Disk-Search Key be used as the first record in a block, and other Doc records follow in the same block.  This whole block can be duplicated multiple times on the media.

## Disk-Search Key

This is a string whose only purpose is to make it easy to find these records in a rough disk sector search.  The exact content is TBD.  **Discussion welcome.**  Use a UUID and the name of this project, so it is unique.

## Media Information

This is formatted as a JSON string.  Keys recognized (and useful to recovery software) include `block_size` and `alignment`.  This is to be used to make the search for blocks efficient.  Note that recovery may be done on a *copy*, such as a file made by reading raw bytes from media.  Thus, the sector size and other media information cannot be determined automatically, and the files were not necessary prepared optimally for the media in which they were being recovered from.

Other keys may be present, to characterize the media especially for recovery purposes.  Useful keys used by implementations will be documented here as they are found.  Suggested keys include `media_type` and `file_system`.

Example,

    { "block_size": "4096",  
      "alignment": "2048",  
      "media_type": "Blu-Ray Disc"  
    }

## Maker Information

This is formatted as a JSON string.  Keys recognized include `writing_program`, `burning_program`, with subkeys `name`, `version`, `platform`, `parameters`.  This can describe which tool was used to prepare the Parity blocks and records.  It might also be useful to know how the media was prepared, so similar information can be provided for the "burning" tool.

Example,

    { "writing_program": {
       "name": "Reference ParN", "version": "2015-Aug-14 test code", "platform":"Linux x64",
       "parameters": "--this --that -v1 --blah-blah" }
    }

Note that the `parameters` in particular might be recorded as a string or as a nested associative array.

This is also where extensions should be declared.  In particular, which private-use records subtypes, and how vital or optional they may be for a recovery program to understand them.  **TBD.**

## Data Set Inventory

This is formatted as a JSON string.  This is meant to describe the data set, such as that it's part of a back-up plan and what schedule it followed.  It might be some kind of inventory identification for tracking this data set elsewhere.

Common useful keys for common purposes **will be described here**.

## Notes

Any text, without any structure to be parsed.