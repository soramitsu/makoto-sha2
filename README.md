# SHA-2 digest family

SHA-224, SHA-256 and all four SHA-512 family variants, including SHA-384. The SHA-512 streaming API also accepts a length-delimited prefix of a caller-owned buffer with `sha512::update_prefix`.

The public `sha2::compress` operation applies one unpadded 64-byte SHA-256 block to an eight-word chaining state under the same FIPS 180-4 compression contract used by the streaming hash.

## Modules

- [sha2](src/sha2.spec.mkt) · [implementation](src/sha2.mkt)
- [sha512](src/sha512.spec.mkt) · [implementation](src/sha512.mkt)

## Use with Kamotsu

This [Makoto](https://github.com/soramitsu/makoto) source library uses the package name `sha2`. With a matching Kamotsu toolchain on your path, run these commands from a directory for sibling checkouts.

```sh
git clone https://github.com/soramitsu/makoto-sha2.git sha2
kamotsu --package sha2 check
kamotsu --package sha2 test
```

A sibling application can import the package from its `Kamotsu.toml`.

```toml
[dependencies]
sha2 = { path = "../sha2" }
```

## License

[Apache License 2.0](LICENSE).
