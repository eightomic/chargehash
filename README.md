# ChargeHash

[![ChargeHash](chargehash.jpg)](https://github.com/eightomic/chargehash)

ChargeHash (as a [proprietary](mailto:eightomic@proton.me) product of [Eightomic](https://eightomic.github.io)) is the evolved string hash (non-cryptographic) that has excellent non-cryptographic output quality (passed SMHasher3 `--extra` tests), excellent non-cryptographic security properties (light resistance against both HashDoS and length-extension attacks), low-footprint implementation (efficient memory usage and small code size), no division/modulus/multiplication operators and ultra-fast speed (relative to the aforementioned constraints).

Each mention of ChargeHash refers to each of the following 30 variants individually (`chargehash32x1x1`, `chargehash32x4x1`, `chargehash32x8x1`, `chargehash32x12x1`, `chargehash32x16x1`, `chargehash32x1x2`, `chargehash32x4x2`, `chargehash32x8x2`, `chargehash32x12x2`, `chargehash32x16x2`, `chargehash32x1x4`, `chargehash32x4x4`, `chargehash32x8x4`, `chargehash32x12x4`, `chargehash32x16x4`, `chargehash64x1x1`, `chargehash64x4x1`, `chargehash64x8x1`, `chargehash64x12x1`, `chargehash64x16x1`, `chargehash64x1x2`, `chargehash64x4x2`, `chargehash64x8x2`, `chargehash64x12x2`, `chargehash64x16x2`, `chargehash64x1x4`, `chargehash64x4x4`, `chargehash64x8x4`, `chargehash64x12x4` and `chargehash64x16x4`) [implemented in C](chargehash.c) (requiring the `stdint.h` header to define unsigned integral types for an 8-bit `uint8_t`, a 32-bit `uint32_t` and a 64-bit `uint64_t`).

The byte-copying alignment in each ChargeHash implementation must be consistent to the byte-copying alignment in each replaced hash function implementation.

Each of the following speed benchmark results (with `gcc -O0` from an AMD A4-9120C) log the fastest process execution speed among several repetitions of hashing 1 million pseudorandom keys (with varying key lengths `1 2 3 4 5 6 7 8 12 16 32 64 128 256`) in a blocking loop.

The `chargehash32x1x1` function uses a `uint32_t` `seed` integer to hash a `key` array of `key_length` `uint8_t` integers (with a `uint8_t` byte hashed in each loop iteration) and return a `uint32_t` digest.

```
                   Elapsed Milliseconds                                   SMHasher3

chargehash32x1x1   35 48 51 59 66 76  81  88  109 146 254 484 862  1668   Passed
goodoaat           49 58 71 84 96 110 123 135 188 238 447 850 1780 3378   Passed
```

The `chargehash32x4x1` function uses a `uint32_t` `seed` integer to hash a `key` array of `key_length` `uint8_t` integers (with 4 `uint8_t` bytes hashed in each loop iteration) and return a `uint32_t` digest.

```
                   Elapsed Milliseconds                            SMHasher3

chargehash32x4x1   34 37 38 48 48 51 49 53 62 71 107 181 322 626   Passed
murmur3a           40 40 46 48 56 51 51 75 85 91 126 196 354 784   Failed
```

The `chargehash32x16x1` function uses a `uint32_t` `seed` integer to hash a `key` array of `key_length` `uint8_t` integers (with 16 `uint8_t` bytes hashed in each loop iteration) and return a `uint32_t` digest.

```
                    Elapsed Milliseconds                             SMHasher3

chargehash32x16x1   33 35 37 39 43 45 45 47 56 64  93  151 269 503   Passed
xxhash32            38 58 57 48 55 56 63 56 58 72  101 163 291 539   Failed
cityhash32          55 48 56 61 75 76 76 73 75 111 99  212 372 685   Failed
lookup3             49 52 54 52 51 52 53 53 58 97  146 269 475 926   Failed
```

`chargehash32x8x1`, `chargehash32x12x1`, `chargehash32x1x2`, `chargehash32x4x2`, `chargehash32x8x2`, `chargehash32x12x2`, `chargehash32x16x2`, `chargehash32x1x4`, `chargehash32x4x4`, `chargehash32x8x4`, `chargehash32x12x4`, `chargehash32x16x4`, `chargehash64x1x1`, `chargehash64x4x1`, `chargehash64x8x1`, `chargehash64x12x1`, `chargehash64x16x1`, `chargehash64x1x2`, `chargehash64x4x2`, `chargehash64x8x2`, `chargehash64x12x2`, `chargehash64x16x2`, `chargehash64x1x4`, `chargehash64x4x4`, `chargehash64x8x4`, `chargehash64x12x4` and `chargehash64x16x4` aren't developed yet.
