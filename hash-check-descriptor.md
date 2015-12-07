A hash check descriptor describes how a block will be hashed.  This describes the algorithm and the size of the result, and is extensible for future changes.

The block descriptor is made up of two fields packed into a single integer.  Normal hash descriptors will encode as one byte, but this is not a limitation and the scheme is extensible.

- p : 4 bits
- h : as large as needed, but 3 bits will allow the hash descriptor to fit in one byte

To encode the hash descriptor as a non-negative integer, compute `h*16+p`.

The `h` value indicates the algorithm or general kind of hash to use.  The meaning of `p` is a parameter specific to each hash.

The values for h are:

- 0 ⇒ light-duty
- 1 ⇒ [SHA-256](https://en.wikipedia.org/wiki/SHA-2)
- 2&ndash;6 ⇒ reserved for future use
- 7&ndash;63 ⇒ implementation-specific extensions

Possible future uses include using a secure HMAC, “rolling” hashes good for finding block boundaries, and of course newer hash algorithms.  Besides potential security improvements, hash algorithms for non-cryptographic purposes might be introduced for efficient running, making use of SIMD instructions or GPU processing while avoiding things that are problematic in high-speed parallelizable implementations.

## light-duty

The values for `p` indicate:

- 0 ⇒ None.  No hash code is present, and the block does not include any space for it.  This is logically a zero-length hash.  Note that the descriptor for h=p=0 is the integer 0, which encodes as the single byte 0.
- 1 ⇒ [MurmurHash](https://en.wikipedia.org/wiki/MurmurHash) in two bytes
- 2 ⇒ MurmurHash in 4 bytes
- 3&ndash;15 ⇒ reserved.

The specific version of [[Murmurhash]] will be documented here, since there have been numerous revisions that are incompatible.

## SHA-256

The computed hash is truncated to a specified length based on the value of `p`:
- 0 ⇒ reserved
- 1 ⇒ 4
- 2 ⇒ 6
- 3 ⇒ 8
- 4 ⇒ 10
- 5 ⇒ 12
- 6 ⇒ 14
- 7 ⇒ 16
- 8 ⇒ 18
- 9 ⇒ 20
- 10 ⇒ 22
- 11 ⇒ 24
- 12 ⇒ 26
- 13 ⇒ 28
- 14 ⇒ 30
- 15 ⇒ 32 bytes (no truncation of the SHA-256)

# general notes

The hash algorithm is fed a stream of contiguous bytes as specified by its use case.  There is no additional specification such as including salting or the length itself, specified here.  The individual hash algorithm will have its own specific rules, e.g. how to pad the final data block.