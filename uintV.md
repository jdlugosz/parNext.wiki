To encode an arbitrary length but compact integer, the encoding is variable length.

# Unsigned

For an Unsigned value (uintV), a prefix indicating the number of bytes in total is `n` bits to indicate that `n` bytes are needed.  There are `n-1` leading `1` bits followed by a terminal `0` bit.  The remainder of bits in the byte are used as the most significant bits in the encoded value.  Subsequent bytes follow as big-endian.

A value that can be represented in 7 bits will be encoded as one byte, which is itself, as it has a most-significant bit in that byte of 0.

Values that fit in 14 bits are encoded as `[10xxxxxx][yyyyyyyy]` where `xxxxxx` is the most significant byte and `yyyyyyyy` is the least significant.  

Values that need 8 bytes, with 56 bits available for the value, will be `[11111110][b1][b2][b3][b4][b5][b6][b7]` where b1 through b7 are the value in big-endian order.

A 63-bit value fits in 9 bytes, but if you need a full 64-bit value (the highest bit in a 64-bit word is a 1) then you need 10 bytes: `[11111111][10xxxxxx][b2][b3][b4][b5][b6][b7][b8][b9]`  This can actually hold 70 bits, but with only 64 needed the x's are all zero, and b2 through b9 are the 64-bit value in big-endian.

# Signed

This specification does not use any sintV values.  For completeness, it is briefly defined here.

The sign bit, to be sign extended into the extracted value, is included in the payload bits.  So, in the one-byte case of 7 payload bits, `[0xxxxxxx]` you have the range of values &neg;64 through +63 inclusive.