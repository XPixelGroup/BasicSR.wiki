# Faster IO speed

During training, loading data from your storage device or decompressing the images may be the **bottlenecks**, especially using DIV2K dataset with 2K resolution. How to speed up the IO? We can improve it from the following aspects:

1. Put your training data in [**SSD (Solid-State Drive)**](https://en.wikipedia.org/wiki/Solid-state_drive), if your machine has one. Reading data from SSD is much faster than reading from [HDD (Hard Disk Drive)](https://en.wikipedia.org/wiki/Hard_disk_drive). 
1. Crop the images to **sub-images**, if you use 2K-resolution images like DIV2K dataset. Actually, during training, the data loader crops the images and only uses 128\*128 or 192\*192 patches. There is no need to read the whole large images. You can use [`extract_subimgs_single.py`](https://github.com/xinntao/BasicSR/blob/master/codes/scripts/extract_subimgs_single.py) to crop sub-images. In my settings, I crop the DIV2K images to 480\*480 sub-images with a sliding window of step = 240.
1. Employ **lmdb** format. Reading raw images from your storage devices consumes a lot of CPU resources due to the decompression for each image. The usage is very simple and it is worthy to use lmdb format.

## How to create the lmdb files
1. Put the training images into a folder.
2. Run the script [`codes/scripts/create_lmdb.py`](https://github.com/xinntao/BasicSR/blob/master/codes/scripts/create_lmdb.py). Remember to modify the configurations in the script.
3. In `.json` files, just write the lmdb path, for example:
```
"dataroot_HR": "/mnt/SSD/xtwang/BasicSR_datasets/DIV2K800/DIV2K800_sub.lmdb",
"dataroot_LR": "/mnt/SSD/xtwang/BasicSR_datasets/DIV2K800/DIV2K800_sub_bicLRx4.lmdb",
```

The following are **more concrete steps to prepare the DIV2K dataset for training x4 models in my settings, i.e., {HR and LR lmdb pairs}**: 

1. Put the 800 DIV2K training images in a folder like `/mnt/SSD/xtwang/BasicSR_datasets/DIV2K800/DIV2K800`.
1. Crop the original DIV2K HR image into sub-images usign the script [`codes/scripts/extract_subimgs_single.py`](https://github.com/xinntao/BasicSR/blob/master/codes/scripts/extract_subimgs_single.py) with default configurations. Remember to modify the `input_folder` and `save_folder` configurations with yours.
1. Generte the bicubic down-sampled sub-images with the MATLAB and the script [codes/scripts/generate_mod_LR_bic.m](https://github.com/xinntao/BasicSR/blob/master/codes/scripts/generate_mod_LR_bic.m). Note that we directly downsample the cropped sub-images to sub-LR images.
1. Create the lmdb files for HR images - `DIV2K800_sub.lmdb` using the script [`codes/scripts/create_lmdb.py`](https://github.com/xinntao/BasicSR/blob/master/codes/scripts/create_lmdb.py).
1. Create the lmdb files for LR images - `DIV2K800_sub_bicLRx4.lmdb` using the script [`codes/scripts/create_lmdb.py`](https://github.com/xinntao/BasicSR/blob/master/codes/scripts/create_lmdb.py).

*Note that* we use a modified format of `lmdb`, so the generated lmdb files can only be used in BasicSR. You can see what's inside lmdb folder in the next section. 
## What's inside lmdb?
(If you only want to create and use the lmdb format, you can skip it.)