# Computer Vision Projects

A collection of computer vision projects covering classical image processing, feature detection, image alignment, stereo vision, optical flow, and deep learning. These projects were built as standalone implementations to demonstrate core computer vision concepts through working code, visual outputs, and experiment-driven analysis.

The repository focuses on both **from-scratch algorithmic implementation** and **practical computer vision workflows** using Python, NumPy, OpenCV, SciPy, and deep learning tools.

## Projects

| Project | Description | Key Topics |
|---|---|---|
| [Image Filtering, Hybrid Images, and Denoising](./01-image-filtering-hybrid-images) | Implements Gaussian filtering, manual 2D convolution, hybrid image generation, and denoising comparisons. | Convolution, Gaussian filters, frequency separation, hybrid images, denoising |
| [Multi-Scale Face Detection and Image Blending](./02-multiscale-face-detection-blending) | Builds multi-scale image representations for face detection and image blending. | Gaussian pyramids, template matching, normalized correlation, Laplacian blending |
| [Texture Synthesis](./03-texture-synthesis) | Generates new texture images by sampling from local neighborhoods in a source texture. | Non-parametric synthesis, patch matching, SSD, neighborhood search |
| [RANSAC and Panorama Stitching](./04-ransac-panorama-stitching) | Estimates robust geometric transformations and stitches overlapping images into panoramas. | Feature matching, homographies, RANSAC, image warping, panorama stitching |
| [Stereo Vision and Optical Flow](./05-stereo-optical-flow) | Computes depth and motion cues from pairs or sequences of images. | Stereo correspondence, disparity maps, epipolar geometry, Lucas-Kanade optical flow |
| [Deep Learning for Computer Vision](./06-deep-learning-vision) | Trains and evaluates neural-network-based models for visual recognition tasks. | Neural networks, CNNs, classification, training loops, evaluation |

## Highlights

- Implemented core computer vision algorithms from scratch.
- Built visual pipelines for filtering, blending, matching, alignment, depth, motion, and classification.
- Compared classical algorithms with optimized library implementations.
- Organized each assignment as a standalone project with its own README, results, and explanation.
- Emphasized visual outputs and qualitative analysis to make the results easy to inspect.

## Skills Demonstrated

- Image filtering and convolution
- Gaussian and Laplacian pyramids
- Hybrid image construction
- Template matching and normalized correlation
- Texture synthesis
- Feature matching and robust model fitting
- Homography estimation and panorama stitching
- Stereo correspondence and optical flow
- Neural networks and CNN-based visual classification
- Experiment design and result visualization

## Tech Stack

- Python
- NumPy
- SciPy
- OpenCV
- PIL / Pillow
- Matplotlib
- Jupyter Notebook
- PyTorch / TensorFlow, depending on the deep learning project

## Repository Structure

```text
computer-vision-projects/
├── 01-image-filtering-hybrid-images/
├── 02-multiscale-face-detection-blending/
├── 03-texture-synthesis/
├── 04-ransac-panorama-stitching/
├── 05-stereo-optical-flow/
├── 06-deep-learning-vision/
└── README.md
```


Each project folder contains its own README with setup instructions, implementation details, and sample results.

## Running the Projects

Most projects are notebook-based. To run a project:

```bash
cd <project-folder>
pip install -r requirements.txt
jupyter notebook
```

Some projects may require specific datasets or input images. See the README inside each project folder for project-specific instructions.

## Note

These projects are based on work completed for **CPSC 425: Computer Vision at the University of British Columbia**. The repository has been reorganized and rewritten as a portfolio-style collection of standalone computer vision projects.
