# `src/engine/crypto`

The two cryptographic primitives the P4K format needs, implemented from their standards so the engine has no crypto library dependency. Neither is meant for general-purpose security work: they cover exactly what `Data.p4k` uses.

Source: [`src/engine/crypto`](https://github.com/Ishikudeska/SCXtool/tree/723dc50fae6494aff37c6c174f27b04829633f19/src/engine/crypto)

Notes: [the comments that used to be in these files](Notes-src-engine-crypto), each linked to the line it described.

## `Aes128.h` / `Aes128.cpp`

AES-128 (FIPS-197), used to decrypt P4K entries CIG marks as encrypted.

- `Aes128` expands a 16-byte key into round keys once; `encryptBlock` and `decryptBlock` work on single 16-byte blocks. The S-box and the multiplication tables are built at compile time (`constexpr`).
- `cbcDecrypt(aes, iv, data)` decrypts CBC data **in place**, with no padding (the P4K format doesn't pad). `data.size()` must be a multiple of 16.
- `iv` is updated as it goes, so a large entry can be decrypted in chunks: pass the same `iv` to the next call and it continues the chain. `p4k/Archive` relies on this to stream big entries.
- `cbcEncrypt` exists only so the tests can build encrypted archives (`tests/engine/P4kBuilder.h`).

The key itself is CIG's fixed key, defined in `p4k/Archive.cpp`; the IV is all zeros.

## `Sha256.h` / `Sha256.cpp`

SHA-256 (FIPS 180-4). P4K entries carry a SHA-256 of their stored bytes in CIG's `0x5003` extra field, and `p4k::Archive` uses this to verify entries (`scxtool verify` checks a whole archive).

- Incremental: `update()` any number of times, then `finish()` for the digest.
- `hash(data)` does it in one call; `toHex(digest)` gives the lower-case hex form for messages and tests.

Tested against the standard test vectors in `tests/engine/tst_crypto.cpp`.
