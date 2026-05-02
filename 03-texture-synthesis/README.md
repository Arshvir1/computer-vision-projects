# Texture Synthesis — Non-Parametric Hole Filling

This project demonstrates a patch-based, non-parametric texture synthesis and hole-filling pipeline.

## Contents

- `Holefill.py` — main script to run the hole-filling demo
- `polyselect.py` — interactive polygon selector for fill/texture regions

## Required image assets (place these in the same folder):

- dog.jpg
- dogs.jpeg
- donkey.jpg
- donkey2.jpg
- boat.jpeg
- results.jpg

## Quick start

1. (Optional) Create a virtualenv and activate it.
2. Install dependencies:

```
pip install matplotlib==3.8.0 ipympl pillow numpy
```

3. Run the interactive selector (optional):

```
%run polyselect.py
```

4. Run the hole-fill demo:

```
%run Holefill.py
```

### Notes

- Notebook outputs are preserved in the notebook.
