# `src/engine/crypto`

Notes moved out of the source files in `src/engine/crypto`. Line links point at commit [`e3dbf89`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5), the last version with the notes still in the code.

## [`Aes128.cpp`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/crypto/Aes128.cpp)

**[Line 76](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/crypto/Aes128.cpp#L76)** · `inline void subShift(std::uint8_t *s)`

> State is column-major: s[col * 4 + row].

## [`Aes128.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/crypto/Aes128.h)

**[Line 9](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/crypto/Aes128.h#L9-L10)** · `class Aes128`

> AES-128 block cipher (FIPS-197). Only what the P4K format needs: CBC with
> no padding, decrypting in chunks. Encryption exists for the tests.

**[Line 25](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/crypto/Aes128.h#L25-L27)** · `void cbcDecrypt(const Aes128 &aes, Aes128::Block &iv, std::span<std::uint8_t> data);`

> CBC over `data` in place. `data.size()` must be a multiple of 16. `iv` is
> updated to the chaining value for the next chunk, so a long stream can be
> processed in pieces.

## [`Sha256.h`](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/crypto/Sha256.h)

**[Line 10](https://github.com/Ishikudeska/Smart-Citizen-plus-plus/blob/e3dbf891fcbb470fe39a52a1e023bfbca2631ad5/src/engine/crypto/Sha256.h#L10-L11)** · `class Sha256`

> SHA-256 (FIPS 180-4). P4K entries carry a SHA-256 of their stored bytes in
> CIG's 0x5003 extra field; this verifies them.
