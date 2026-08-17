# ltc_scrypt

A wrapper for litecoin's scrypt variant into a Python3 module. This is used
by Dogecoin Core for all QA tests that generate or validate blocks.

### Goal of this module

This module aims to provide a portable and reliable scrypt implementation to be
used in testing and other use cases where performance is not a requirement. The
code in this library is therefore not optimized for performance.

### Installing

Building the module needs a C compiler and the Python development headers:

```
sudo apt-get install build-essential python3-dev
```

Install it into the user site directory with pip:

```
python3 -m pip install --user .
```

Use `--break-system-packages` in addition on distributions that mark the
system interpreter as externally managed, or install into a virtualenv
instead. Do not use `python3 setup.py install`; setuptools has deprecated it.

### Usage

The module exposes a single function, which takes an 80 byte block header
and returns its 32 byte scrypt proof of work hash:

```python
import ltc_scrypt

header = bytes.fromhex(
    "020000004c1271c211717198227392b029a64a7971931d351b387bb80db027f2"
    "70411e398a07046f7d4a08dd815412a8712f874a7ebf0507e3878bd24e20a3b7"
    "3fd750a667d2f451eac7471b00de6659")

digest = ltc_scrypt.getPoWHash(header)
print(digest[::-1].hex())  # 00000000002bef4107f882f6115e0b01f348d21195dacd3582aa2dabd7985806
```

The digest is returned in internal byte order, so reverse it to compare
against a block hash as normally displayed.

### Contributing

Contributions that enhance the goal of this module are welcome, please see the
[Contribution guide](./CONTRIBUTING.md) for more information.

### Issues

If you experience any issues with this software, please file a bug report in
the [issues section](https://github.com/dogecoin/ltc-scrypt/issues/new)

### License

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as
published by the Free Software Foundation, either version 3 of the
License, or (at your option) any later version.

Please refer to [the license file](./LICENSE) for more information.

The files `scrypt.c` and `scrypt.h` are published under a different license as
these have been copied from the Tarsnap online backup system. Please refer to
the respective file headers for more information.
