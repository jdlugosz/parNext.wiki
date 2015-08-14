The [[ECC-Algorithm field|Vital#error-correction-algorithm]] is composed of two subfields, `ecc` and `p`.  When ecc=1 it indicates Reed-Solomon ECC, and p is a parameter:

- 0 ⇒ 16 bits.  This is the same algorithm as used with Par2, so that it can easily share the source code with a Par2 implementation.
- 1 ⇒ 32 bits.  Details to be described.

There is no separate `Vital::Algorithm parameters` record.

## 16-bit, like Par2

See [Parity Volume Set Specification 2.0](http://parchive.sourceforge.net/docs/specifications/parity-volume-spec/article-spec.html) by Nahas et al. Revision 2.0 May 11 2003.

See [A Tutorial on Reed-Solomon Coding for Fault-Tolerance in RAID-like Systems](http://web.eecs.utk.edu/~plank/plank/papers/SPE-9-97.html) by James S. Plank, CS-96-332 (1997) and CS-03-504 (April 2003)

CS-03-504 explains how to make the matrix that holds the parameters for the ECC algorithm, by starting with a (n+m)×n Vandermonde matrix and then transforming it so that the first n rows are the identity matrix, and then the bottom m rows are the recovery constants.

The source code (galois.h) in par2cmdline states that the GF(2<sup>16</sup>) uses the generator 0x1100B.

Par2, in contrast, the recovery rows are generated as with a m×n Vandermonde matrix, but rather than using α = 1,2,3, etc. it chooses α’s that are powers of two, skipping those that have an order not equal to 65535.  There are 32768 valid α’s, and it notes that they begin { 2, 4, 16, 128, 256, 2048, 8192, 16384, 4107, 32856, 17132, ...}.  

The meaning of that, explained in the Par2 Spec, is not completely clear.  In my paraphrase I used "α’s" not "constants" since there are numbers going horizontally and numbers going vertically and "constant" is non-specific.  From the concept involved, we want to choose a base value α so that α<sup>n</sup> is distinct for all possible n.  That is, the α<sub>i</sub> base values illustrated on this [Wikipedia page](https://en.wikipedia.org/wiki/Vandermonde_matrix) for Vandermonde matrix.  The source (reedsolomon.h) in par2cmdline stores these in `ReedSolomon::database`, and and clarifies "When the matrices are initialised: values of the form base ^ exponent are stored (where the base values are obtained from database[] and the exponent values are obtained from outputrows[]"

In ReedSolomon<Galois16>::SetInput, these are calculated as

    logbase= next integer where GCD(65535,logbase) ≠ 1
    base= G(logbase).ALog();

The `G(logbase)` constructor simply takes the internal value as-is from the integer parameter, and ALog is the inverse Log-base-2, in the field.  It's confusing since logbase is taken as a scalar integer, not a field element: how many times the field value is multiplied again by {x}.  The *characteristic* x is 2, which is why the description refers to powers of 2.

### To explain in detail

A field element is a representation of a polynomial with coefficients that are modulo base 2. That is, take the normal meaning of *binary* and change the 2 to an x: The bits are  
⋯ x<sup>3</sup> x<sup>2</sup> x<sup>1</sup> x<sup>0</sup>  
Field elements, to distinguish them from integers, are written in braces: {x<sup>3</sup> + x<sup>0</sup>} is {101<sub>2</sub>} or {5}.








