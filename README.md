# Decoder Collection

This repository contains a collection of different barcode and code decoders implemented in Python. Each decoder is specialized for a specific type of code format.

## Available Decoders

### 1. AZ Tech Decoder
- Location: `az-tech-decoder/decode_aztech.py`
- Purpose: Decodes AZ Tech codes using computer vision techniques
- Dependencies: OpenCV, numpy, pyzbar

### 2. Barcode Decoder
- Location: `barcode-decoder/barcode-decoder.py`
- Purpose: Decodes standard barcodes (1D)
- Dependencies: OpenCV, pyzbar

### 3. Data Matrix Decoder
- Location: `data-matrix-decoder/decode_data_matrix_code.py`
- Purpose: Decodes Data Matrix 2D codes
- Dependencies: OpenCV, pylibdmtx

### 4. MaxiCode Decoder
- Location: `maxicode-decoder/decode_maxicode.py`
- Purpose: Decodes MaxiCode format (commonly used by UPS)
- Dependencies: OpenCV, pylibdmtx

### 5. PDF417 Decoder
- Location: `pdf-417-decoder/decode_barcode.py`
- Purpose: Decodes PDF417 format (2D barcode format)
- Dependencies: Java Runtime Environment, ZXing libraries

### 6. QR Code Decoder
- Location: `qr-code-decoder/qr_code_decoder.py`
- Purpose: Decodes QR codes
- Dependencies: OpenCV, pyzbar

## Setup and Installation

1. Clone the repository:
```bash
git clone https://github.com/Ishemalove/Decoder.git
```

2. Install Python dependencies:
```bash
pip install opencv-python pyzbar pylibdmtx numpy
```

3. For PDF417 decoder, ensure you have Java installed and the required JAR files are in the pdf-417-decoder directory.

## Usage

Each decoder is in its own directory and can be used independently. To use a specific decoder:

1. Navigate to the decoder directory
2. Place your image file in the same directory
3. Run the Python script with your image as input

Example:
```bash
cd qr-code-decoder
python qr_code_decoder.py
```

## Branch Structure

Each decoder is maintained in its own branch:
- `az-tech-decoder`
- `barcode-decoder`
- `data-matrix-decoder`
- `maxicode-decoder`
- `pdf417-decoder`
- `qr-code-decoder`

## Requirements

- Python 3.6+
- OpenCV
- pyzbar
- pylibdmtx
- numpy
- Java Runtime Environment (for PDF417 decoder)

## License

This project is open source and available under the MIT License.