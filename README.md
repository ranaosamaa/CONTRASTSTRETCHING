# Contrast Stretching - Image Processing Assignment

This project demonstrates contrast stretching techniques for grayscale image enhancement using OpenCV and NumPy.

## Overview

Contrast stretching is an image enhancement technique that improves the contrast of an image by expanding the range of intensity values. This project implements two different methods for determining the stretching parameters:

1. **Cut-off Fraction Technique**: Uses a fraction (5%) of the peak histogram value to determine the minimum and maximum pixel values for stretching.
2. **Percentage Technique**: Uses a percentage (5%) of the total number of pixels to determine the minimum and maximum pixel values for stretching.

## Files

- `IMGASSIGNMENT1.ipynb` - Jupyter notebook containing the implementation
- `contrast.png`, `contrast2.png`, `contrast3.png` - Sample grayscale images for processing

## Requirements

- Python 3.x
- NumPy
- OpenCV (cv2)
- Matplotlib
- Google Colab (for running the notebook as-is, or modify paths for local execution)

## Usage

1. Open `IMGASSIGNMENT1.ipynb` in Jupyter Notebook or Google Colab
2. Update the image paths if running locally (currently configured for Google Colab)
3. Run the cells sequentially to:
   - Load and display grayscale images
   - Calculate and visualize histograms
   - Apply contrast stretching using both techniques
   - View the enhanced images and their histograms

## Techniques

### Cut-off Fraction Technique
- Finds the peak value in the histogram
- Calculates a threshold as a fraction (c = 0.05) of the peak
- Determines rMin and rMax by finding the first and last histogram bins that exceed this threshold
- Applies linear stretching from [rMin, rMax] to [0, 255]

### Percentage Technique
- Calculates a threshold as a percentage (5%) of total pixels
- Accumulates histogram values to find rMin and rMax where the cumulative count exceeds the threshold
- Applies linear stretching from [rMin, rMax] to [0, 255]

## Results

The notebook generates:
- Original images and their histograms
- Contrast-stretched images using both techniques
- Histograms of the enhanced images for comparison

