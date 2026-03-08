# Image Stitching using SIFT and Homography (Python & OpenCV)

## Problem
Panoramic images require combining multiple overlapping images into one seamless image. Manually aligning images is difficult due to differences in camera angle, position, and scale.

This project automatically **stitches two overlapping images into a single panorama** using computer vision techniques.

---

## Approach
The project follows a feature-based image stitching pipeline:

1. **Feature Detection**
   - Use **SIFT (Scale-Invariant Feature Transform)** to detect keypoints and descriptors in both images.

2. **Feature Matching**
   - Match keypoints between images using a **Brute-Force matcher**.

3. **Homography Estimation**
   - Estimate a **homography matrix** that maps points from one image to the other.

4. **Outlier Removal**
   - Use **RANSAC** to remove incorrect matches and keep only good correspondences.

5. **Image Warping and Stitching**
   - Warp one image using the homography matrix and merge it with the second image to produce a panorama.

Feature detection, homography estimation, and image warping are standard steps in panorama creation pipelines. :contentReference[oaicite:0]{index=0}

---

## Methods / Algorithms
- SIFT (Feature Detection & Description)
- Brute Force Feature Matching
- RANSAC (Outlier removal)
- Homography Transformation
- Image Warping using OpenCV

---

## Results
The algorithm successfully aligns overlapping images and produces a **stitched panoramic image** that combines both inputs into a single wide-view image.

---

## Technologies Used
- Python
- OpenCV
- NumPy
- Matplotlib
- Jupyter Notebook

---

## Author
Mahmoud Eltabiey
