Final source blocks are prepared from source files.  Most source blocks are exact blocks from source files.  The alignment is important for efficient loading through memory-mapped files and background disk I/O.  Some not-full file blocks are combined to form single source blocks.

1. The final arrangement of source blocks has a unique number for each block.  It should be easy and efficient to map a source block number to the source block or combined block definition.  
2. Blocks from a cohort are widely separated in the file set, so that loss of a whole file is spread out over multiple cohorts.  
3. If unequal lengths are spread over cohorts, each cohort might have either N or N-1 source blocks, which seems like a good idea.  But if one cohort is significantly short, then the parity block count can be reduced in proportion, keeping the same parity block percentage with less waste.

The original drawing of block-nomenclature-1 had point 3 in mind.  7 source blocks and 4 (rounded up from 3½) maintains 50% parity with only half a block extra.  Had it been arranged with 3 short-by-one rows, 9 source blocks would still need 5 (rounded up from 4.2) parity blocks and you would not have needed one more parity block.  

In real use, there will be thousands of source blocks, so having one smaller cohort saves thousands of parity blocks.

Given the single smaller cohort, the numbering is more easily done left-to-right.

On the other hand, dividing the work into cohorts reduces the effectiveness of the redundancy.  Although it says 50%, you can't *really* recover from arbitrary losses: every cohort individually must have enough blocks to recover.  In this diagram, losing 6 blocks (from one cohort) is enough to cause non-recoverable loss, even though you would suppose that 44 blocks could be lost at random.

We don't want the last cohort to be significantly smaller, as that makes it more vulnerable.  For random losses, vulnerability is proportional to its size, so it comes out the same!  Which is better depends on the loss model.  

