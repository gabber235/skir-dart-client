# Why this fork exists

`skir_client` lives in the [skir monorepo](https://github.com/gepheum/skir/tree/main/client-libraries/dart).
This repository holds that directory, currently version 1.0.20 at commit
`9c8403a1e3abdda5ae9b43c4dc20e271927a896b`, plus two fixes upstream does not have:

1. **Decoding 64 bit values on web.** `ByteData.getInt64` throws when Dart is compiled to
   JavaScript, so no `timestamp`, large `int64` or large `hash64` could be decoded in a browser. The
   fork reads two 32 bit words, and throws for a value JavaScript cannot hold exactly.
   See `_decodeSignedInt64` in `lib/src/binary_utils.dart` and `test/binary_utils_test.dart`.
2. **Strings that start with a byte order mark.** `utf8.decode` drops a leading U+FEFF, so such a
   string changed in a binary round trip. The fork puts it back. See `_StringSerializer.decode` in
   `lib/src/primitive_serializers.dart`.

Use the release from pub.dev again once it has both.

## Known problem, not fixed here

Encoding has the same web problem as decoding. `_BinaryWriter.writeLongLe` shifts by 32 bits and
more, which JavaScript cannot do, so in a JavaScript build a `timestamp`, or an `int64` or `hash64`
outside 32 bits, is written with a wrong upper half and no error. WebAssembly builds are correct.

## Updating

Copy `client-libraries/dart` of the wanted release over this repository, commit that alone, then
reapply the commit that adds the two fixes. The tests named above fail when a fix is lost.
