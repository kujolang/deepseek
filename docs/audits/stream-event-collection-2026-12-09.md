# Streaming event collection performance

Append each successfully decoded event to the result array. This removes per-event indexed replacement of a preallocated array and the final slice.

On Kujo 1.10.0, in seven alternating timed pairs of a 1,200-frame synthetic UTF-8 stream after warmup, median parsing time was 291.06 ms before and 54.56 ms after. Parsed results matched exactly, including CRLF, multiline event payloads, invalid JSON, and non-object payloads. The offline release gate passed on both revisions.
