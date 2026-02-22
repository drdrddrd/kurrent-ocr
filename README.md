# Kurrent OCR Batch Transcription (Kraken + TrOCR)

This script batch-processes `.jpg` images of handwritten Kurrent text, segments each page into text lines using **Kraken (blla)**, transcribes each line with a **TrOCR Kurrent model**, and saves the result as a `.txt` file next to the image. It also visualizes the detected line segmentation overlay for inspection.

## What it does
- Scans an input folder for `*.jpg` / `*.JPG`
- Loads:
  - `microsoft/trocr-base-handwritten` (processor)
  - `dh-unibe/trocr-kurrent` (model)
- For each image:
  - Corrects orientation via EXIF (`ImageOps.exif_transpose`)
  - Segments text lines with `kraken.blla.segment`
  - Displays segmentation overlay with line numbers
  - Crops each line region and runs OCR
  - Writes one output file per image: `image_name.txt`

## Installation
```bash
pip install kraken transformers torch pillow matplotlib numpy
```

## Configuration
Edit these paths in the script:
```python
INPUT_FOLDER  = "/path/to/your/images"
OUTPUT_FOLDER = INPUT_FOLDER  # saves .txt next to images
```

## Usage
Run the script (e.g., in a Python environment or notebook). It will print progress, show a segmentation plot for each image, and write transcriptions to `.txt` files.

Output example:
- `page_001.jpg` → `page_001.txt`
- `page_002.JPG` → `page_002.txt`

## Notes
- The segmentation visualization uses `matplotlib` and will open a figure for each processed image.
- Very small detected regions are skipped (`width < 10` or `height < 5`).
- GPU is not required, but using one can significantly speed up transcription.

## Dependencies
- Kraken (blla line segmentation)
- Hugging Face Transformers (TrOCR)
- Torch
- Pillow
- Matplotlib
- NumPy
