The Arnold records are similar to Alice records, but giving hash values for the generated Parity blocks.

- Type/Generation : uintV — type "Arnold" is 2, generation is 0 for the non-nested use.
- instance : uintV — each Arnold record is numbered.
- block descriptor of the blocks being augmented here.  This may be different than the block size used for the block containing this record, but all source blocks and parity blocks (of the same generation) must be the same size.
- hash check descriptor of the blocks.  This may be different than the hash used on the block containing this record.
- first PBN : uintV — The parity block number (PBN) of the first block's hash code listed.
- PBN count : uintV — How many hash codes are listed in this record.  They are given consecutive PBN's.
- hash code values.  This is an array of (PBN count) with each value being the size indicated by the source hash descriptor field.

Note that unlike Alice records, Arnold records don't have to deal with short blocks because every Parity block is a complete block.