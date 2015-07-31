A metadata block contains the following structure:

- [[block descriptor]] : uintV
- [[hash check descriptor]] : uintV
- records — length understood after reading previous two fields.
- hash — size specified through the hash check descriptor

## records

## hash

The hash, as specified by the hash check descriptor, is computed on the block's contents starting from the first byte (the block descriptor) up to the place where the hash would go.  That is, if the hash size is `hash_size`, the hash is fed a sequence of `block_size - hash_size`.