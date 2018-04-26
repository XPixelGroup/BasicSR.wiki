# Instructions for [data]
Purpose: generating data for train, validation and test of the model.

## General:
* use cv2 package
* there are three modes:
    1. `train`: need both LR and HR images.
    2. `val`: need both LR and HR images (almost the same as `train` mode)
    3. `test`: only have LR images as input.

