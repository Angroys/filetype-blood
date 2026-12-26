# filetype-blood: a port of the Python library filetype in Blood

filetype-blood is an independent port of part of the Python library [filetype](https://github.com/h2non/filetype.py) 1.2.0 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: the type of a file from its first bytes. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/formats.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`guess`, `guess_mime`, `guess_extension`, `match`, `get_type`, the `image_match` and `is_image` families for all groups and all 79 file types, from bytes, paths and files

**Limits:** No own types: `add_type` and the second argument of `match` are missing. Data with more than 900 Zstandard frames that hold no data is refused, where the original fails with a RecursionError.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/filetype-blood.git
cd filetype-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("filetype")
```

## Tests

4 tests in Blood, and 526 cases with the same result as the original. The port refused 1 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Types of 7 different files | 0.134 | 0.0107 | 12 times faster |
| A JPEG image | 0.00162 | 0.0013 | 1.2 times faster |
| A text file, which matches no type | 0.031 | 0.00158 | 20 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can filetype-blood replace the Python library filetype?

Only for the part it covers: `guess`, `guess_mime`, `guess_extension`, `match`, `get_type`, the `image_match` and `is_image` families for all groups and all 79 file types, from bytes, paths and files. No own types: `add_type` and the second argument of `match` are missing. Data with more than 900 Zstandard frames that hold no data is refused, where the original fails with a RecursionError. For input it does not cover it stops with an error. You build it yourself, and importing filetype still loads the original.

### Is filetype-blood faster than filetype?

In the main task (Types of 7 different files) this project measured 0.134 ms for the original and 0.0107 ms for the Blood version, which is 12 times faster. No measured task was slower.

### Does filetype-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
