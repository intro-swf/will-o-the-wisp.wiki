This project considers an SWF file to be in **normalized form** if the following conditions are all true:
+ The chunk stream is uncompressed (so the first 3 bytes of the file will always be `FWS`, not `FWC`)
+ There exists no chunk in the chunk stream that:
  + has less than 63 bytes of chunk body data
  + uses a 5-byte header instead of a 1-byte header

Normalized form is only useful when considering round-trip conversions - converting from SWF to [[Multi File Form]] and back to SWF, and then comparing the result to the original. You should make sure the input is in normalized form before doing this, otherwise there are likely to be discrepancies.