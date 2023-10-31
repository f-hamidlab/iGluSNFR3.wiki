## Initial Screening

In each pixel, the maximum delta F over F was estimated from the maximum and median of the raw fluorescence intensity. 

A top-hat filter was used to correct for the uneven illumination in the field of view. The correction might not be obvious to the eyes in the image, but it improved the segmentation.

The function `graythresh` was used to identify regions of interest. It computes a global threshold using Otsu's method.

The following figures show the initial steps of segmentation.

![image](https://github.com/f-hamidlab/iGluSNFR3/blob/main/Figures/Fig1_FirstFrame.png)
![image](https://github.com/f-hamidlab/iGluSNFR3/blob/main/Figures/Fig2_MaxDFoF.png)
![image](https://github.com/f-hamidlab/iGluSNFR3/blob/main/Figures/Fig3_TopHatFilter.png)
![image](https://github.com/f-hamidlab/iGluSNFR3/blob/main/Figures/Fig4_Thresholding.png)

## Filtering to Remove Noise

There were two steps of filtering. The first step was to remove pixels with a small signal-to-noise ratio (SNR). Since event detection was done with slope detection, SNR was calculated as the maximum slope divided by the standard deviation. Pixels with SNR smaller than `ops.SNR_thres` will be removed.

The second step was to remove pixels with a drifting baseline. This was done by calculating the error between the baseline and its linear fit and comparing it to the threshold `ops.BL_drift_thres`. The figure below shows an example of the errors in each pixel in a trial.

![image](https://github.com/f-hamidlab/iGluSNFR3/blob/main/Figures/Fig5_BaselineDriftThreshold.png)

## Detecting Events for Each Pixel

Parallel computing is recommended for this part. If the computer does not allow parallel processing, modify `parfor` in the script to `for`.

An event in each pixel was defined with the following criteria:

1.  Rising slope > threshold defined by `ops.m_mode` and `ops.m_thres`, currently set as `'SD'` and `3`

2.  DFoF > 3 * SD

3.  If the previous peak is within `ops.maxISI`, the event would be included.

4.  If the duration of the rising slope is within `ops.rising_time_thres`, the event would be included.

Pixels with no event detected were removed. The following figure shows the mask after the above steps of processing. Most of the elongated structures in the previous step have been removed.

![image](https://github.com/f-hamidlab/iGluSNFR3/blob/main/Figures/Fig6_PxMask.png)

## 2.2.4 Defining Regions of Interest

ROIs were defined using the built-in MATLAB function `regionprops`. The first figure below shows the label mask after defining ROI. The second figure below shows the DFoF for each pixel in an ROI. The third figure below shows the average delta F for the ROI. Any event that only occurs in 1 pixel, within an ROI of more than 1 pixel, will be excluded from the analysis.

![image](https://github.com/f-hamidlab/iGluSNFR3/blob/main/Figures/Fig7_LabelMask.png)
![image](https://github.com/f-hamidlab/iGluSNFR3/blob/main/Figures/px_ROI030.png)
![image](https://github.com/f-hamidlab/iGluSNFR3/blob/main/Figures/signal_ROI030.png)

## Clustering Events

For any ROI of area more than 1 pixel, location of each event was determined on the map of delta F. 2D Median filter was used to smooth out noise in the spatial domain before applying the `findpeaks_2d` function. If only one or no spatial peak was detected (due to a small area), a weighted average approach would be used to determine the location of event. @fig-findpeaks2d shows examples of an ROI with two synapses firing individually/ at the same time.
