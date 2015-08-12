The [[ECC-Algorithm field|Vital#error-correction-algorithm]] is composed of two subfields, `ecc` and `p`.  When ecc=0 it indicates *dummy* or *trivial* ECC, and p is a parameter.

Values for p:
- 0 ⇒ copy.
- 1 ⇒ XOR.

These are meant to handle the case where there is a very small amount of source material, very small amount of redundancy, or desire simple mirroring. (For a very small amount of source material, you could also make the block size *small* to have more blocks.) 

## copy algorithm

The `copy` algorithm simply makes a copy of the source block.  There can be only one source block, though the block size can be as large as necessary to cover the entire source material.   You can only have one source block, but can have as many parity blocks as desired: it simply makes more copies of the same thing.

## XOR algorithm

The `XOR` algorithm makes a XOR of the source blocks.  Only one result is possible, but like `copy` multiple parity blocks are allowed and are identical copies of the same thing.




