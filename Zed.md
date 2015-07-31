A Zed record indicates that the rest of the record region in a block is not used.

The padding is structured and must be exactly as shown to be understood as a legal record.

The length is understood as the remaining room.  The bytes count down the number of remaining bytes, with the least significant byte used if more than 256 bytes of padding is needed.

For example, if there is 27 bytes left after the last record in a block, they are filled with:

    00 1A 19 18 17 16 15 14 13 12 11 1F 1E 1D 1C 1B 1A 10 09 08 07 06 05 04 03 02 01

The record parser, upon seeing the 00 for the next record type, knows to expect padding and verifies the rest of the pattern

