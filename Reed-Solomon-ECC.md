The [[ECC-Algorithm field|Vital#error-correction-algorithm]] is composed of two subfields, `ecc` and `p`.  When ecc=1 it indicates Reed-Solomon ECC, and p is a parameter:

- 0 ⇒ 16 bits.  This is the same algorithm as used with Par2, so that it can easily share the source code with a Par2 implementation.
- 1 ⇒ 32 bits.  Details to be described.

There is no separate `Vital::Algorithm parameters` record.
