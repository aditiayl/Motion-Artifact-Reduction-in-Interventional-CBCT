# Motion Artifact Reduction in Interventional CBCT

**Evaluation of Deep Learning for Motion Artifact Reduction in Interventional CBCT: Image Quality and Anatomical Preservation**

A course project for **ME.210.707: Deep Learning for Medical Imaging**  
**Author:** Aditia Yuliyanto

## Overview

This project evaluates whether the choice of loss function affects motion-artifact reduction and anatomical preservation in simulated interventional cone-beam computed tomography (CBCT).

Three models with the same 3D Residual U-Net architecture were trained on paired motion-corrupted and motion-free image volumes:

- `res_unet_l1` — L1 loss
- `res_unet_mse` — mean squared error (MSE) loss
- `res_unet_struct` — a combined L1, normalized cross-correlation (NCC), and gradient L1 loss

The models were compared using image-quality metrics and representative visual results. The findings illustrate a trade-off between intensity fidelity, structural similarity, and performance on difficult cases.

> **Research project only:** This work uses simulated data and is not intended for clinical use or diagnosis.

## Project goals

- Reduce motion artifacts in reconstructed CBCT volumes.
- Compare three loss functions while keeping the model architecture consistent.
- Assess both image-level similarity and anatomical edge preservation.
- Examine representative successful and failure cases.

## Dataset

The project used paired synthetic CBCT mini-slabs derived from **88 abdominal MDCT scans** in the TCIA Lymph Node Abdomen collection. The processed dataset contains **444 three-dimensional mini-slabs** stored in HDF5 files.

Each sample contains:

- `moIm`: motion-corrupted input volume
- `fixIm`: motion-free reference volume

The reported images were resampled to a `600 × 600` grid with voxel dimensions of `0.5 × 0.5 × 0.5 mm³`. Motion was simulated using deformable fields with randomly assigned amplitude, frequency, phase, and center.

The dataset is not included in this repository. Please obtain it from its source and follow the applicable data-use terms. Confirm the dataset’s licensing and any access requirements before sharing it.

### Data split

Training, validation, and test samples were assigned using a fixed split index stored in `splits.json`. The report notes that the partition sizes and patient-level separation should be verified against that file before reproducing the evaluation.

## Model and training

The model is a 3D U-Net with global residual learning. It estimates a correction that is added to the input volume:

```text
prediction = input + network(input)
