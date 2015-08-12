In order to understand how to process the Source blocks and their relationship to Parity blocks, essential information is needed concerning just how this is done.

- Type/Generation : uintV — type "Vital" is 7, generation is 0 for actual source files.
- subtype : uintV
- (instance : uintV) — present for subtypes having an odd number.  Those with even numbers cannot be repeated so don't need instance numbers.

## subtype
- 0 ⇒ ID Code
- 2 ⇒ Error Correction Algorithm.
- 3 ⇒ Error Correction Algorithm parameters (if needed).
- 4 ⇒ Block counts.
- 5 ⇒ Cohort Algorithm.
- 6 ⇒ Cohort Algorithm parameters (if needed).


### ID Code

Todo: see [[keyed hash]]  
record details here.

### Error Correction Algorithm

This is the main essential parameter that explains how the Parity blocks are created.  Records of this subtype contain another field:

- ECC-Algorithm : uintV

composed of two fields

- p : 4 bits
- ecc : as many bits as needed

with the encoded value computed as `ecc*16+p`.

The only defined value is ecc=0 indicating [[Reed-Solomon|Reed-Solomon ECC]] error correction over a finite field.  It does not use a separate Algorithm parameters record.
The value of p is then

- 0 ⇒ 16 bits.  This is the same algorithm as used with Par2, so that it can easily share the source code with a Par2 implementation.
- 1 ⇒ 32 bits.  Details to be described.

### Block counts

- number of Source blocks : uintV — This is the number of source blocks, after any kind of combining of the original file input blocks, so it may be a smaller number than the number of Alice record hash blocks.
- number of Parity blocks : uintV
- number of Source stripes : uintV
- number of Parity stripes : uintV
- number of Cohorts : uintV

 -- use an illustration --

Note that the number of Source blocks doesn't necessary divide exactly into the number of Source stripes, so some cohorts will have one less source block.  Likewise for Parity blocks/stripes/cohorts.

### Cohort Algorithm

This specifies how the original input source blocks are mapped to the algorithm input blocks, with possible combining of short input source blocks.

- Cohort-Algorithm : uintV

composed of two fields

- p : 4 bits
- c : as many bits as needed

with the encoded value computed as `c*16+p`.

The only defined value is c=0 with p=0, indicating [[straightforward mapping with automatic tail-end combining of short blocks|Block Cohort Formation]].  The separate Cohort-Algorithm parameter record is not used.  It is there for future values of `p` which indicate explicit control over how short blocks are combined, which would need a long list of values to control it.

### extra parameters

The details, including how to determine the length in general, has not yet been specified.

Possibility:  use text as json, to provide lists and keyed values in an open ended way for complex specification.  Compress as with Betty records, so these may need compression and partnumber fields too.




