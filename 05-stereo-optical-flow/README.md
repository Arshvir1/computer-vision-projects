# Stereo & Optical Flow (Assignment 05)

Description

- Examples and utilities for stereo disparity estimation and dense optical flow.

Dependencies

- Python 3.8+
- numpy
- opencv-python
- Pillow
- matplotlib

Included files and example inputs

- `stereo-optical-flow.ipynb` — this notebook (text edited to standalone tone; code unchanged).
- `problem1_stereo/part1_left.png`, `problem1_stereo/part1_right.png`, `problem1_stereo/part1_gt.png` — stereo demo inputs and ground truth.
- `problem1_stereo/main_stereo.py`, `problem1_stereo/problem1.py` — stereo example scripts.
- `problem2_flow/part2_street_frame1.png`, `problem2_flow/part2_street_frame2.png`, `problem2_flow/part2_things_frame1.png`, `problem2_flow/part2_things_frame2.png` — flow demo frames.
- `problem2_flow/main_flow.py`, `problem2_flow/problem2.py`, `problem2_flow/utils.py` — flow example scripts.

Quick start

1. Install dependencies:

```bash
pip install numpy opencv-python Pillow matplotlib
```

2. Open and run the notebook in order to reproduce the stereo and flow demos.

3. Alternatively run example scripts:

```bash
python problem1_stereo/main_stereo.py   # stereo demo
python problem2_flow/main_flow.py       # optical flow demo
```
