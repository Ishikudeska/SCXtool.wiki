# Notes: `src/engine/crypto`

The comments that used to sit in the source files of `src/engine/crypto`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code. What each file does is in [`src/engine/crypto`](Code-src-engine-crypto).

## `Aes128.cpp`

**[Line 76](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/crypto/Aes128.cpp#L76)** · above `inline void subShift(std::uint8_t *s)`

State is column-major: s\[col \* 4 + row\].

## `Aes128.h`

**[Lines 9–10](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/crypto/Aes128.h#L9-L10)** · above `class Aes128`

AES-128 block cipher (FIPS-197). Only what the P4K format needs: CBC with no padding, decrypting in chunks. Encryption exists for the tests.

**[Lines 25–27](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/crypto/Aes128.h#L25-L27)** · above `void cbcDecrypt(const Aes128 &aes, Aes128::Block &iv, std::span<std::uint8_t> data);`

CBC over `data` in place. `data.size()` must be a multiple of 16. `iv` is updated to the chaining value for the next chunk, so a long stream can be processed in pieces.

## `Sha256.h`

**[Lines 10–11](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/src/engine/crypto/Sha256.h#L10-L11)** · above `class Sha256`

SHA-256 (FIPS 180-4). P4K entries carry a SHA-256 of their stored bytes in CIG's 0x5003 extra field; this verifies them.
