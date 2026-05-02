# RANSAC Panorama Stitching

Description

- Robust feature matching and panorama assembly using SIFT descriptors, ratio-test matching, and RANSAC homography estimation.

Dependencies

- Python 3.8+
- numpy
- opencv-python
- Pillow
- matplotlib

Required data (examples included in `data/` and `images/`)

- data/Rainier1.png .. Rainier6.png (+ corresponding .pkl files)
- data/Hanging1.png, data/Hanging2.png (+ .pkl)
- data/fountain0.png, data/fountain4.png (+ .pkl)
- data/garden0.png, data/garden3.png, data/garden4.png (+ .pkl)
- data/irving_out3.png, data/irving_out5.png, data/irving_out6.png (+ .pkl)
- data/scene.pgm, data/scene.key (example keypoint inputs)
- images/main_match1.png .. main_match4.png, images/main_proj.png, images/pano1.png .. pano5.png, images/ubc1.png .. ubc3.png

Quick start

1. Install dependencies: `pip install numpy opencv-python Pillow matplotlib`
2. Open and run the notebook: `ransac-panorama-stitching.ipynb` (recommended for exploration).

Scripts

- `main_match.py`: examples for running Match / MatchRANSAC and visualizing matches.
- `test_pano.py`: runs a homography test and displays a warped merge result.
- `main_proj.py`: visualize projected keypoints under a homography.
- `main_pano.py`: convenience wrapper `create_pano()` for building panoramas from an image list.

Usage examples

- Run the provided panorama example (Rainier sequence) inside the notebook or call `create_pano` from `main_pano.py` with:
  - `image_list` as a list of file paths without extensions (e.g. `['./data/Rainier1', './data/Rainier2', ...]`)
  - recommended parameters: `num_iter=50`, `tol=10`, `ratio_thres=0.9`, `canvas_width=1000`, `canvas_height=600`.

Notes

- Do not change code unless you intend to modify algorithm behavior; the notebook text explains helper functions and recommended parameters.
- If using `.pgm` + `.key` inputs, ensure both files are present for each image (or use corresponding `.pkl` pairs in `data/`).
