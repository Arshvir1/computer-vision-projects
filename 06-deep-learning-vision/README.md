# Deep Learning for Vision (Assignment 06)

Description

- Examples and utilities for training CNNs on CIFAR-10 and running simple detection/visualization demos.

Dependencies

- Python 3.8+
- torch (PyTorch) and torchvision
- numpy
- matplotlib
- Pillow
- tqdm

Included files and example inputs

- `deep_learning.ipynb` — notebook (text edited to standalone tone; code unchanged).
- `hw_utils.py` — helper utilities for training, plotting, and detection visualization.
- Sample images: `dog_bike.jpg`, `penguins.jpg`, `hulk.jpg`, `statues.jpg`, `ironman.jpg`, `cat_dog.jpg`, `birb.jpg`.
- CIFAR-10 dataset files under `data/cifar-10-batches-py/` (batches and `test_batch`) — included for quick experiments.

Quick start

1. Install dependencies (choose CPU or CUDA build of PyTorch appropriate for your machine):

```bash
pip install torch torchvision numpy matplotlib pillow tqdm
```

2. Open `deep_learning.ipynb` and run cells in order to reproduce training and demo examples.

3. Example functions:

- `spawn_train_show(...)` in `hw_utils.py` — builds, trains a small CNN, and plots metrics.
- `apply_mask_rcnn(image_path, model, topk, device)` — visualize detection masks and boxes using a detection model.
