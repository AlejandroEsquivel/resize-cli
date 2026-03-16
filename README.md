# resize-cli

> Terminal CLI to resize images while preserving aspect ratio.

## Install

```bash
npm install -g resize-cli
```

## Usage

```
$ resize <input> [options]

Options
  --max-width,  -w  Maximum width for resized images
  --max-height, -h  Maximum height for resized images
  --out-dest,   -o  Output destination directory path
  --suffix,     -s  Suffix appended to resized filenames

Examples
  $ resize ./images/**/* -w 450 -h 450
  $ resize ./images/**/* -w 450 -h 450 -o ./dist/images/
  $ resize ./images/**/* -w 450 -h 450 -o ./dist/images/ -s ".min"
```

## Options

| Flag | Alias | Description |
|------|-------|-------------|
| `--max-width` | `-w` | Maximum width constraint (pixels) |
| `--max-height` | `-h` | Maximum height constraint (pixels) |
| `--out-dest` | `-o` | Output directory for resized images |
| `--suffix` | `-s` | Suffix added before the file extension (e.g. `.min` → `image.min.jpg`) |

## How it works

1. Reads the original dimensions of each image using [`image-size`](https://github.com/image-size/image-size)
2. Calculates new dimensions that fit within the specified max width/height while maintaining aspect ratio using [`aspectratio`](https://github.com/gokercebeci/aspectratio)
3. Resizes the image using [`resize-img`](https://github.com/kevva/resize-img)
4. Writes the output file (with optional suffix) to the destination directory

All images are processed in parallel.

## Supported formats

- JPEG / JPG
- PNG

## License

MIT
