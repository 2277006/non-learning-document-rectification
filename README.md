# A Non-Learning-Based Pipeline for Geometric Rectification of Curved Document Images 

Smartphone-based document scanning has become increasingly common; however, geometric distortions and illumination inconsistencies introduced during image capture often degrade document readability and OCR performance.
This repository presents a non-learning-based image processing pipeline that automatically rectifies curved and crumpled document images using only low-level visual cues.

The proposed pipeline consists of four main stages: document region segmentation using a Graph Cut algorithm, sequential vertical and horizontal geometric correction based on document contours, illumination correction to reduce shadow distortions, and adaptive grayscale binarization.
Experimental results on the DocUNet dataset demonstrate that the proposed method effectively reduces geometric distortions and improves visual quality through accurate cropping and lighting normalization, leading to enhanced document digitization and text recognition performance.
