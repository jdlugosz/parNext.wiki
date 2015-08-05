# Use Cases

As a set of redundant recovery data, there are various things you might do with it.  These boil down to two general cases, which may both occur at the same time:  Archival Media and Lossy Transmission

## Lossy Transmission and Replication

This is the sole model for which the Par1 and Par2 tools were made, for use with unreliable Internet News servers.

Generally, the user will first download the files of interest, along with a set of validation values.  The validation is performed locally, and if there is any damage detected, the bad pieces can be fetched again, or redundant information can be downloaded instead and a repair performed.  The idea is to be able to download only just enough redundant information, not the entire body of available information.

This implies that the recovery process can handle incomplete data sets, having the information it needs but being possibly aware of other information that it might not need or might fetch on demand.  The server needs to be able to locate the appropriate kind of information.  

It should be friendly to being used on a dumb file server.  E.g. a slow network connection:  You copy the files you want (which can be a subset of the files in the data set), and the validation records.  If repair is necessary, you can copy (or reference over the network) only the data needed for the repair and not copy the entire data set.

## Archival Media

From the network file system example, you can see that the *media* and the *transmission* case really converge on the same idea.  Given a disc, flash drive, cold HDD, or whatever, after mounting the file system you can validate that the files are still OK, and recover via redundant information if needed.  The entire body of metadata and redundant information should be verifiable too, for purposes of checking the media before returning to cold storage.  

If recovering, it should tolerate bad/missing recovery information gracefully, rather than having to recopy the entire media first and run the recovery on the copy.

The recovered files can be placed in a different location than the original, which is what we have in the slow network model, too.  In general the original media should be read-only.

## Archival Media, Extreme Recovery

If a piece of media is damaged so that the file system itself cannot be used, or some files are missing and "undeleted", an extreme recovery mode is to scan the media as a set of raw blocks, without any knowledge of how they were arranged as files.

## Preparing a data set

Consider this work flow:
* Copy a bunch of files to a backup disk
* generate the ParN data
* validate the ParN correction data on the backup disk against the *original* file locations.

This is a way to ensure that the files are correctly copied, without requiring extra un-needed binary file comparisons via other tools.  So, it should be possible for the tool to point to validation records in one place and the files to validate in another, even if the same named files exist in the same location as the validation records.

In general, the arrangement of where the extra files (metadata and parity records) go on the media should be flexible.  There may be a standard default arrangement, but you can always tell it where to look for each separately.

# Scalability

Par2 is limited to about 30000 stripes of source data, and a similar amount of parity data.  This does not scale well for protecting entire HDD-sized backups, as the size of each stripe gets very large.  An analysis of [[stripe vs. cohort size]] is detailed on its own page.  Suffice to say that we don't want to be limited to a small number of stripes, and computers continue to get faster with more memory, as well has having larger file sets to protect.

Regardless of striping (large, few stripes might be just fine), the *tool* should handle huge data sets easily and automatically, even if that means automatically breaking things up into smaller batches.

Likewise, doing a validation on an entire huge drive should be a simple command, at most pointing to one of the metadata files to get started.  It should figure out the rest by itself, without having to manually repeat in different directories or with different named file sets.

# Computer Size

Primary development and design is done assuming a 64-bit computer, with gigabytes of RAM.  Getting it to run on a smaller computer (perhaps with practical limits in file-set size and options) is secondary.  If you are doing a heroic recovery on a terabyte travel drive, take it to the nearest high-end workstation, and don't even think about running it on your phone.  OTOH, simple validation can reasonably be done with a dedicated light-duty program running on very small platforms.

# Choice of Algorithms

## Hash

SHA-2 is king.  It is in current use everywhere, and development on a SHA-3 is "just in case", not because of any existing weakness.  The normal use is to validate against accidental damage, not malicious tampering, so cryptographic features to that end are not needed.  We just need good dispersion in the hash.

For light duty checking, with a very short check word, the Murmurhash can be used.  If a hash has good dispersion it doesn't matter which is used, so a fast efficient routine can be used where minimal checking is needed.

## Deletion Channel

For the main event, there are several choices possible for handling the redundant data blocks.

Par2 uses Reed-Solomon with GF(2<sup>16</sup>).  This is well understood and has stood the test of time, but newer techniques are available.

Tornado codes are much more efficient for large data sets, but are not fully trusted mathematically, and there is a lack of existing code to build on.  [[Tornado codes]] also need a hierarchy of correction rather than all blocks being the same: we want to at least make sure that this framework can *handle* that so that Tornado codes or other "different" systems can be dropped in without having to re-tool the common code that supports the algorithms.

Reed-Solomon as used in Par2 should be available as an option, so that existing code can be shared between both programs.  Reed-Solomon with GF(2<sup>32</sup>) is presumably slower so it can be used (only) when larger cohorts are desired.

Moving forward, algorithms can be chosen for their ability to run on GPUs and to take advantage of any special CPU instructions provided for cryptography.  It should be simple to drop in a different implementation and let the rest of the support code feed it the blocks to operate on.

# Portability

The reference implementation should be written in standard C++ and be built on Windows, Mac, and Linux
x64 platforms.  It stresses ease of understanding and maintainability over speed.  Portions may have more optimal alternatives, and these can be checked against the straightforward versions.

There should be extensive automated unit testing for important parts of the code.

