
# Interoception in the Brain

**Author:** Paula García Rivera

**Date:** December 11th 2026

**Neurosynth term:** [interoceptive](https://neurosynth.org/analyses/terms/interoceptive/)

## About this project
This project visualizes the brain regions associated with interoception, using meta-analysis data from Neurosynth. For this, I made a brain map of the regions associated with interoception, centered on a point with a really strong association in the right anterior insula (42, 20, 2). I also made a histogram that shows that most voxels have relatively low values and only a few reach very high values, suggesting that the strongest associations are concentrated in a few regions, like the anterior insula.


## Contents
| File | Description |
|---|---|
| `Interoception.ipynb` | The notebook with the code, figures and explanations |
| `anatomical.nii.gz` | Anatomical MRI scan  |
| `interoceptive_uniformity-test_z_FDR_0.01.nii.gz` | Functional map for "interoceptive" (uniformity test) |
| `pull_request.png` | Screenshot of my pull request to another student |

## Python packages used
- glob
- nibabel
- nilearn
- matplotlib
- numpy
