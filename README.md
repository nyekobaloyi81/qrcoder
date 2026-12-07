# QR Code Maker

A small Python script that creates a QR code from text or a URL and saves it as an image.

## Requirements

Python 3 and the `qrcode` package with Pillow support:

```bash
python -m pip install "qrcode[pil]"
```

## Usage

Run the script and enter the text or URL to encode, followed by the output image filename:

```bash
python qrcode_maker.py
```

For example, enter `https://github.com` as the text and `github.png` as the filename. The image is saved in the current working directory.

## Example

The QR code below encodes GitHub:

![QR code example for GitHub](github.png)
