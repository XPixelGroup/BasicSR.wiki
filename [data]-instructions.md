Purpose: generate a data loader for the model in train, validation or test phase.

## General
* use *cv2* package
* there are three phases:
    * `train`: need both LR and HR images
    * `val`: need both LR and HR images (almost the same as `train` phase)
    * `test`: only have LR images as input

## Modes
1. **LRHR_pair**: generating paired LR, HR image patches.
1. Scenes:
    1. give both LR and HR folder paths - `dataroot_HR`, `dataroot_LR`. **Note**: the pair relation is established by the file orders in LR and HR folder.
    1. give only HR folder path - `dataroot_HR`. It will generate corresponding LR image on-the-fly and now only support *bilinear* down-sampling using *cv2*.
    1. give only HR folder path and subset_file path. It will only read images in the subset **txt** file. For example, we only need part of ImageNet to train (by removing low quality images). **Note**: only used in train phase and now only support on-the-fly down-sampling.
    1. give only LR folder path - `dataroot_LR`. Only used in test phase.
1. Other options:
    1. `reverse`: It will reverse returned LR and HR image patches. Useful during learning a degradation model (e.g. from HR to LR). **Note**: forget about the confusing names. This will only return HR image patches as *LR*...

