# Native transport response limits

The native request supplies the Kujo runtime's 8 MiB response limit and rejects injected response bodies that exceed that limit or are not text. Its deadline must be a positive finite number. Valid replies preserve existing provider fields and result envelopes.

The native and applicable driver fixtures passed through the repository's offline release gate. Added fixtures verify the transport option and typed native errors. Where a stream parser is present, it now checks total UTF-8 bytes before joining or parsing the stream. The stream fixture exercises that aggregate limit. The gates require no provider credentials.
