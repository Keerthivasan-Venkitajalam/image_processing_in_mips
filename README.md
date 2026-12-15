<div align="center">

# Image Processing in MIPS

### Blur, edge detection and thresholding, written in assembly

**An interactive MIPS assembly program that opens a 24-bit BMP, lets you blur it, extract edges with Prewitt or Sobel masks or threshold it, and writes the result back to disk.**

[![MIPS](https://img.shields.io/badge/MIPS-assembly-6E4C13?style=for-the-badge)](#)
[![Runs in](https://img.shields.io/badge/Runs%20in-MARS%20simulator-1F6FEB?style=for-the-badge)](#)
[![Ask DeepWiki](https://img.shields.io/badge/Ask-DeepWiki-1F6FEB?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik00IDRoMTF2MmgtMTF6TTQgOWgxNnYyaC0xNnpNNCAxNGgxNnYyaC0xNnpNNCAxOWgxMXYyaC0xMXoiLz48L3N2Zz4=&logoColor=white)](https://deepwiki.com/Keerthivasan-Venkitajalam/image_processing_in_mips)

[Features](#features) • [Run it](#run-it) • [Files](#files)

</div>

---

## Features

The menu in `Image_Processing3.asm`:

| Option | What it does |
|---|---|
| 1. Blurring | box blur, degree 1 to 5 |
| 2. Edge extraction | Prewitt or Sobel masks |
| 3. Threshold | binary image at a threshold from 0 to 255 |
| 4. Change image | load another BMP |
| 5. Apply current effect | write the edited image |
| 6. Reset | go back to the original |

The program checks the file signature and reports a file that is not a BMP. `image_processing.asm` holds the image routines, including contrast adjustment of colour images, with the registers each one uses documented at its top.

## Run it

1. Install the [MARS MIPS simulator](https://dpetersanderson.github.io/) (Java).
2. Open `Image_Processing3.asm`, assemble it and run it.
3. When asked, enter the name of a BMP file in MARS's working folder, for example `img.bmp`.

Large images take a while: every pixel goes through the simulator.

## Files

| File | What it is |
|---|---|
| `Image_Processing3.asm` | the interactive program |
| `image_processing.asm` | image-processing routines |
| `img.bmp` | a test image |
| `image_processing_mips.pdf`, `.pptx` | report and slides |

No licence has been chosen, so the default copyright applies.
