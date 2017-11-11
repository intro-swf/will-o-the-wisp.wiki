This project considers an SWF file to be in **normalized form** if the following conditions are all true:
+ The chunk stream is uncompressed (so the first 3 bytes of the file will always be `FWS`, not `FWC`)
+ There exists no chunk in the chunk stream that uses a five-byte header but has less than 63 bytes of body data