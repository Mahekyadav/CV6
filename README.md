# Digital Image Processing Practicals

Four practicals on basic image processing and computer vision using Python and OpenCV.

**Name:** Mahek Yadav

## Practicals

| No. | Title | Main topics |
|---|---|---|
| 1 | Grayscale Image Conversion and Analysis | OpenCV and manual grayscale conversion, statistics, histograms |
| 2 | RGB Channel Extraction and Visualization | Channel splitting, RGB and HSV vegetation segmentation |
| 3 | Image Negative and Binary Thresholding | Negative, fixed, Otsu and adaptive thresholding |
| 4 | Geometric Image Transformations | Rotation, translation, scaling, flipping, interpolation |

---

## Practical 1: Grayscale Image Conversion and Analysis

**Objective:** Convert colour images to grayscale and analyse their brightness and contrast.

- Read three kinds of images (portrait, printed document, outdoor photograph)
- Convert to grayscale with OpenCV and with the weighted formula `Gray = 0.299R + 0.587G + 0.114B`
- Compare weighted conversion with equal-weight conversion
- Calculate minimum, maximum, mean and standard deviation
- Plot intensity histograms and identify the highest and lowest contrast images

## Practical 2: RGB Channel Extraction and Visualization

**Objective:** Analyse colour channels and detect possible vegetation regions.

- Convert BGR to RGB and extract the Red, Green and Blue channels
- Calculate the mean intensity of each channel and reconstruct the image
- Create an RGB mask where green is greater than both red and blue
- Segment green regions in HSV colour space
- Compare the RGB and HSV results

## Practical 3: Image Negative and Binary Thresholding

**Objective:** Separate text from background in document images.

- Generate the image negative using `S = 255 - r`
- Apply fixed thresholds of 80, 127, 180 and 200
- Apply Otsu's and adaptive thresholding
- Calculate the percentage of black and white pixels
- Compare readability and segmentation quality

## Practical 4: Geometric Image Transformations

**Objective:** Study how geometric transformations affect size, orientation and quality.

- Rotate by 30°, 45°, 90° and 180°
- Translate by 50 and 100 px horizontally, and 30 and 60 px vertically
- Scale by 0.5, 1.5 and 2.0, and flip horizontally and vertically
- Compare Nearest Neighbour, Bilinear, Bicubic and Area interpolation

**Result:** In these tests, Bicubic was most suitable for enlargement and Area interpolation for reduction, especially at 4x.

---

## Tools used

- Python
- OpenCV
- NumPy
- Matplotlib
- Pandas and scikit-image 
- Google Colab
- Google drive's image folder

## How to run

1. Open the required notebook (`.ipynb`) in [Google Colab](https://colab.research.google.com).
2. Select **Runtime → Run all**.
3. Upload the input images when asked, or add them to the Colab Files panel.
4. Check the outputs, observations and conclusions in the notebook.

To run locally:

```bash
pip install opencv-python numpy matplotlib pandas scikit-image jupyter
jupyter notebook
```

Cells that use `google.colab` for uploading files may need changes to run locally.
