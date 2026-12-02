# Image Steganography in C

## Project Overview

Image Steganography is a C programming project that implements data hiding using the **Least Significant Bit (LSB) technique**.

The project hides secret information inside a BMP image by modifying the least significant bits of image data. The encoded image can then be used to retrieve the hidden information through the decoding process.

The implementation supports both encoding and decoding operations using command-line arguments.

## Features

- Hide secret files inside BMP images.
- Extract hidden information from encoded images.
- Uses the Least Significant Bit (LSB) technique.
- Magic string verification to identify encoded images.
- Stores secret file extension and file size.
- Generates a stego image containing hidden data.
- Supports command-line based encoding and decoding.

## Technologies Used

- **Programming Language:** C
- **Concepts:** File Handling, Bitwise Operations, Pointers, Structures
- **Algorithm:** Least Significant Bit (LSB) Steganography
- **Compiler:** GCC

## How It Works

### 1. Encoding

The encoding process hides secret data inside a source BMP image.

Steps involved:

1. Read the source BMP image.
2. Read the secret file.
3. Check whether the image has sufficient capacity.
4. Copy the BMP header into the output image.
5. Embed the magic string (`#*`) into the image data.
6. Embed the secret file extension size and extension.
7. Embed the secret file size.
8. Encode the secret file data using LSB modification.
9. Copy the remaining image data.

### 2. Decoding

The decoding process extracts hidden information from the stego image.

Steps involved:

1. Open the encoded BMP image.
2. Decode and verify the magic string.
3. Extract the secret file extension size.
4. Extract the secret file extension.
5. Extract the secret file size.
6. Decode the hidden file data.
7. Reconstruct the extracted file.

## Project Structure

```text
Image-Steganography-in-C/
│
├── main.c
├── encode.c
├── encode.h
├── decode.c
├── decode.h
├── common.h
├── types.h
│
├── beautiful.bmp
├── stego.bmp
├── secret.txt
│
└── README.md
```

## Compilation

Compile the source files using GCC:

```bash
gcc main.c encode.c decode.c -o steganography
```

## Execution

### Encoding

```bash
./steganography -e beautiful.bmp secret.txt stego.bmp
```

Arguments:

- `-e` – Encoding operation
- `beautiful.bmp` – Source image
- `secret.txt` – Secret file
- `stego.bmp` – Output stego image (optional; defaults to `stego.bmp`)

### Decoding

```bash
./steganography -d stego.bmp output
```

Arguments:

- `-d` – Decoding operation
- `stego.bmp` – Encoded image
- `output` – Base name for the extracted file (optional; defaults to `output`)

The decoder appends the extracted file extension to the output name.

## Sample Files

| File | Description |
|---|---|
| `beautiful.bmp` | Original source image |
| `secret.txt` | Sample secret data |
| `stego.bmp` | Image containing encoded data |

## Concepts Learned

- Bitwise operators and LSB manipulation
- File handling in C
- Reading and writing binary image data
- Structures and enumerations
- Pointers and function modularity
- Command-line argument handling
- Encoding and decoding logic

## Author

**M. K. Jayanth Kumar**

Embedded Software / C Programming Enthusiast

---

*This project was developed as part of my C programming and Data Structures learning journey.*
