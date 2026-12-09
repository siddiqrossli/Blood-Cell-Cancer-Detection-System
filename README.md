<div align="center">

# Blood Cell Cancer Detection System

A MATLAB desktop app that segments white blood cells in microscope images and extracts shape and intensity features for analysis.

<img src="https://skillicons.dev/icons?i=matlab" alt="MATLAB" />

</div>

## Overview

Spotting abnormal white blood cells starts with separating each cell from the background. This project compares five classic image segmentation methods on the same blood smear image, side by side, and measures the segmented cell so the results can be compared.

The repository includes 25 sample images across five cell types (BA, ERB, MO, MYO and NGS) to try the app with.

## Features

- Load a blood cell image (JPG, PNG or BMP) and view the original, intermediate mask and final mask together.
- Choose one of five segmentation methods:
  - **Otsu** thresholding
  - **K-means** clustering (`imsegkmeans`)
  - **Watershed** transform
  - **Morphology** (thresholding with opening and closing)
  - **Colour** segmentation in HSV space
- Extract features from the largest segmented cell: area, perimeter, eccentricity, solidity and mean intensity.
- Run every method on one image and compare all feature sets in a single table.
- Save the extraction notes as a text file.

## Tech stack

| Area | Tools |
| :--- | :--- |
| Language | MATLAB |
| Image processing | Image Processing Toolbox (`graythresh`, `imsegkmeans`, `watershed`, `regionprops`, morphological operations) |
| Interface | MATLAB `uifigure` app, with an App Designer file (`app1.mlapp`) |

## Getting started

### Prerequisites

- MATLAB R2019b or later (for `uifigure` components)
- Image Processing Toolbox

### Run the app

1. Clone the repository and open the `CANCER DETECTION IN BLOOD CELL SYSTEM` folder in MATLAB.
2. Run the GUI from the Command Window:

   ```matlab
   BloodCellSegmentationGUI
   ```

3. Click **Load Image**, pick a file from `images/`, choose a method and click **Run Segmentation**.

### Test one method on its own

Each method has a small test script that opens a file picker and plots the result:

```matlab
testBloodCellOtsu
testBloodCellKMeans
testBloodCellWatershed
testBloodCellMorphology
testBloodCellColor
```

## Project structure

```text
CANCER DETECTION IN BLOOD CELL SYSTEM/
├── BloodCellSegmentationGUI.m     # Main app: load, segment, compare, export notes
├── app1.mlapp                     # App Designer project file
├── segmentBloodCell<Method>.m     # Otsu, KMeans, Watershed, Morphology, Color
├── testBloodCell<Method>.m        # Stand-alone test script for each method
└── images/                        # 25 sample blood cell images
```

## Author

**Muhamad Siddiq Rossli** · [Portfolio](https://siddiqrossli.vercel.app/) · [GitHub](https://github.com/siddiqrossli)
