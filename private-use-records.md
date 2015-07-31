The private use record contains a subtype field, as the first field after the type/generation.

Values for subtype between 0x80 and 0xFFF inclusive may be used freely.  Note that these encode as two bytes.  Otherwise, values must be registered here, so usage is not duplicated.  This allows interoperability between implementations, ensuring that a data set produced by one program can be read by another without confusion.

Furthermore, the existence of private-use records should be declared along with the writing-implementation information in the XXX-TBD record somewhere in the data set.

