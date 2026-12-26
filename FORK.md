# Why this fork exists

This is `skir_client` 1.0.12 plus two fixes that upstream does not have in any release up to 1.0.20:

1. **Decoding 64 bit values on web.** `ByteData.getInt64` throws when Dart is compiled to
   JavaScript, so no `timestamp`, large `int64` or large `hash64` could be decoded in a browser. The
   fork reads two 32 bit words, and throws for a value JavaScript cannot hold exactly.
   See `_decodeSignedInt64` in `lib/src/binary_utils.dart` and `test/binary_utils_test.dart`.
2. **Strings that start with a byte order mark.** `utf8.decode` drops a leading U+FEFF, so such a
   string changed in a binary round trip. The fork puts it back. See `_StringSerializer.decode` in
   `lib/src/primitive_serializers.dart`.

Use the release from pub.dev again once it has both and compiles to JavaScript.

## Why it stays on 1.0.12

Upstream archived the repository this was forked from. The library now lives in
[`client-libraries/dart` of the skir monorepo](https://github.com/gepheum/skir/tree/main/client-libraries/dart).
Its releases from 1.0.13 to 1.0.20 do not compile to JavaScript: `_numToInt64` in
`primitive_serializers.dart` holds the literal `9223372036854775807`, which JavaScript cannot
represent.

## Known problem, not fixed here

Encoding has the same web problem as decoding. `_BinaryWriter.writeLongLe` shifts by 32 bits and
more, which JavaScript cannot do, so in a JavaScript build a `timestamp`, or an `int64` or `hash64`
outside 32 bits, is written with a wrong upper half and no error. WebAssembly builds are correct.

## Updating

Copy `client-libraries/dart` of the wanted release over this repository, commit that alone, then
reapply the two fixes. The tests named above fail when a fix is lost.
