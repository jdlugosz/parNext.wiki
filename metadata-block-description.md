A metadata block contains the following structure:

- [[block descriptor]] : uintV
- [[hash check descriptor]] : uintV
- [[records]] — length understood after reading previous two fields.
- hash ⊻ id-code — size specified through the hash check descriptor

## records

The bulk of the block contains records.  The length of this portion is understood as being everything up to the hash field.  The record portion must be filled out completely, ending with the [[Zed]] record to pad out the length, if necessary.

Each record has its own header and an implicit length based on its contents.  Multiple records are concatenated together to fill up this region.

## hash check code

The hash, as specified by the hash check descriptor, is computed on the block's contents starting from the first byte (the block descriptor) up to the place where the hash would go.  That is, if the hash size is `hash_size`, the hash is fed a sequence of `block_size - hash_size`.

The hash is XOR-ed with the id-code for this data set.  See [[keyed hash]] for an explanation of the need for this id code.  Note that the id-code is itself stored in a [[Vital|Vital#id-code]] record.  The first `hash_size` bytes are taken from the id-code, to match the size of the hash.