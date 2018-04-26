A data loader for our models in train, validation and test phases.

## General
* use **cv2** package
* there are three phases:
    * `train`: needs both LR and HR image patches;
    * `val`: needs both LR and HR images (almost the same as `train` phase);
    * `test`: only takes LR images as input;

## Modes
- **LRHRRefDataset**
    - Functions
        - generates **paired LR, HR** images; used in SRResNet, SRGAN(paired D) and etc.
        - with an extra **unpaired ref image** for Discriminator; used in SRGAN(unpaired D) and etc.
    - Scenes
        - given both **LR and HR** folders - `dataroot_HR`, `dataroot_LR`. *Note*: the pair relation is established by file orders in LR and HR folders.
        - given **only HR** folder - `dataroot_HR`. It will generate corresponding LR image on-the-fly. Now only support `INTER_LINEAR` down-sampling using *cv2*.
        - given a **subset file** and **only HR** folder - `subset_file`, `dataroot_HR`. It will only read images in the subset txt file. For example, part of ImageNet is used to train our model (by removing low quality images). *Note*: only used in train phase and now only support on-the-fly down-sampling.
        - given **only LR** folder - `dataroot_LR`. Only used in test phase.
        - extra **unpaired ref images** - `dataroot_ref`. *Note*: only used in train phase.
    
    - Other options:
        - `reverse`: It will reverse returned LR and HR images. Useful when learns a degradation model (e.g. from HR to LR). *Note*: It will only return HR images as *LR* and LR images as *HR*, so forget about the confusing names.
    - Support scenes:
<p align="center">
  <img src="https://c1.staticflickr.com/1/905/40813078035_2565e1b8c6_z.jpg" width="360">
</p>


