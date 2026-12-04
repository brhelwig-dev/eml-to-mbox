# eml-to-mbox

Convert `.eml` files into a single Unix [mbox](https://en.wikipedia.org/wiki/Mbox) file.

Accepts either a single `.eml` file or a directory of `.eml` files. Uses only the Python standard library.

## Requirements

- Python 3

## Usage

```bash
./emlToMbox.py inputdir/ output.mbox
./emlToMbox.py input.eml output.mbox
```

If `output.mbox` already exists, messages are appended to it.

In directory mode, only files ending in `.eml` directly inside the directory are read (subdirectories are not searched).

## License

[MIT](LICENSE)
