A metadata block contains the following structure:

- [[block descriptor]] : uintV
- [[hash check descriptor]] : uintV
- records — length understood after reading previous two fields.
- hash — size specified through the hash check descriptor

## block descriptor

The first thing in a block describes the block.  It indicates the size, and notes that this is the correct description to use when reading the rest of it.

The block descriptor is made up of three fields packed into a single integer.  Normal block descriptors will encode as one byte, but this is not a limitation and the scheme is extensible.

The fields are:
- m : 1 bit
- s : 3 bits
- n : as large as needed, but 3 bits will allow the block descriptor to fit in one byte

To encode the block descriptor as a single non-negative integer, calculate `n*16 + s*2 + m`.

The `m` flag indicates the mode used by the `n` value, 0 ⇒ multiple, 1 ⇒ power-of-2.

The `s` value specifies a base value used by `n` *and* an extension mechanism.
- 0 ⇒ Unit. Means 1 in multiples, or 2 in powers.
- 1 ⇒ 16 bytes
- 2 ⇒ 4096 bytes
- 3&ndash;5 ⇒ reserved for future use
- 6 ⇒ private, implementation-defined
- 7 ⇒ block format extension.  This value indicates that the metadata block description on this page is **not** being used, but something has superseded it.

The `n` value is a count.  If m indicates multiples, then the block size is `(n+1)*base`.  If m indicates powers, then the block size is `2↑n * base` where `↑` means exponentiation. 

### examples

Example 1:  m=1 (power), s=1 (16 bytes), n=7.   
The value of the characteristic field is 111&thinsp;001&thinsp;1 binary, or 0x73, or **115**.  Being less than 128, it encodes as-is in a uintV as itself in one byte.

Since the power-of-2 mode is specified, the multiplier is 2↑7 or 128.  The block size is 128*16 = 2048 bytes, the underlying sector size for typical optical media like DVD.

Example 2:  m=0 (multiple), s=2 (4096 bytes), n=0.  
The characteristic field is 000&thinsp;010&thinsp;0, or 0x04 or **4**.  This encodes as one byte, with that value.

The multiplier is (0+1), so the block size is 4096.  This is the sector size in newer hard drives, or at least the common cluster size in older drives.

Example 3:  If you want a block size of 64Ki, use a base of 4Ki with a multiplier of 16.  This can be encoded either as m=0, n=15; or as m=1, n=2.  The former will not encode as a single byte since n needs more than three bits, so the latter is preferred:  010&thinsp;010&thinsp;1 or 0x45 or 69.  You could also represent it using smaller base values, but that would cause the encoding of the field to be larger since n would be higher.  The canonical encoding is that which has the smallest value for n.

Example 4:  If you want a block size of 512, that's 16*32, and since 32 is a power of two, 16*2↑5, so s=1, m=1, n=4.

Example 5:  If you want a block size of 2324, which is used in CD-ROMs, that *can* be represented in a straightforward way: n=2323, s=0 (Unit), m=0 (multiply).  Note that the block size is (n+1)*1, so n is one less than the desired size.  There is no reason to multiply by zero, so the value is biased by one.

This does not fit in one byte.  0x9130 requires three bytes to encode as uintV.






## hash check descriptor
 
## records

