# sqids-blood: a port of the Python library sqids in Blood

sqids-blood is an independent port of part of the Python library [sqids](https://sqids.org/python) 0.5.2 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: short text for numbers without offensive words, the successor of Hashids. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/encoding.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

The `Sqids` class with `encode` and `decode`, any alphabet and the default or an own blocklist

**Limits:** `decode` refuses text that stands for a number above 64 bits. The default blocklist is inside the port and cannot be read from Python.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/sqids-blood.git
cd sqids-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("sqids")
```

## Tests

3 tests in Blood, and 780 cases with the same result as the original. The port refused 1 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Encode 500 numbers | 5.48 | 2.06 | 2.7 times faster |
| Decode 500 texts | 3.16 | 1.44 | 2.2 times faster |
| Encode ten numbers in one text | 0.119 | 0.00957 | 12 times faster |
| Make a Sqids object | 0.0157 | 0.013 | 1.2 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can sqids-blood replace the Python library sqids?

Only for the part it covers: The `Sqids` class with `encode` and `decode`, any alphabet and the default or an own blocklist. `decode` refuses text that stands for a number above 64 bits. The default blocklist is inside the port and cannot be read from Python. For input it does not cover it stops with an error. You build it yourself, and importing sqids still loads the original.

### Is sqids-blood faster than sqids?

In the main task (Encode 500 numbers) this project measured 5.48 ms for the original and 2.06 ms for the Blood version, which is 2.7 times faster. No measured task was slower.

### Does sqids-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
