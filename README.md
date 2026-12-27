# bitfields

Small header of helpers for packing and unpacking register fields. The MAX2871 driver uses it.

The file in this repository is `bitfield.h`. It provides two functions:

- `bitMask(bit_hi, bit_lo)` returns a mask covering those bits, including both ends. `bitMask(12, 5)` covers bits 12 through 5.
- `fieldValue(value, bit_hi, bit_lo)` shifts `value` into that same bit range and clears every other bit.

Bit 0 is the least significant bit. If the bit numbers are out of order, or either one is above 31, both functions return 0.

## Where to put it

The MAX2871 driver includes this header as `<bitfield.h>` and compiles with:

```text
-I/home/mark/projects/embedded-libs/include
```

Clone this repository so `bitfield.h` is at:

```text
~/projects/embedded-libs/include/bitfield.h
```

If you keep the header somewhere else, change that `-I` path in the driver's `library.json` and `platformio.ini`.

## License

Copyright (c) 2025 Mark Stanley. GPL-3.0-or-later. See [LICENSE](LICENSE).
