# Marching cubes without a lookup table

Partial re-implementation of the rule of Delibasis et al. (2001) for the course GBM6700E (Polytechnique Montréal). The surface of the variant is compared with the reference `marching_cubes` of scikit-image, on a sphere and on a femur.

## Files
- `Marching_cube.ipynb`: the code, from the sphere (steps 1 to 4) to the femur, with the metrics.
- `requirements.txt`: the libraries.

## Data
The femur comes from the segmentation `LOWER_EXTREMITY_LEFT.seg.nrrd` of the dataset *visible-human-3d-models* (S. H. Alavi and M. Asseln, 2026, Hugging Face, doi 10.57967/hf/10464, CC BY 4.0). The file is not in this repository. Download it and put it in `data/`:

```
data/LOWER_EXTREMITY_LEFT.seg.nrrd
```

The sphere needs no data.

## Run
```
pip install -r requirements.txt
jupyter notebook Marching_cube.ipynb
```

## Use of generative AI
The cells that start with `# Written with the help of Claude` were written with the help of Claude (Anthropic).
