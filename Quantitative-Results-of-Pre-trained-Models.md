We provide quantitative results of pre-trained models in PSNR metric. Note that PSNR is not well-correlated with perceptual quality and it may not be a good choice for GAN-based/perceptual-driven methods, such as SRGAN/ESRGAN. 

#### MSRResNet
MSRResNet is a modified version of [SRResNet](https://arxiv.org/abs/1609.04802). All the models are trained on DIV2K800 training datasets. <br/>
All the pre-trained models can be downloaded from [pre-trained models (Google Drive)](https://drive.google.com/open?id=1cw-dEpAdwpuQdEC7WJhITwjrn2Tr-hqd). The logs can be downloaded from [logs (Google Drive)](https://drive.google.com/open?id=1CL_MD4saW2_jC7xYA7dODh2pBnXcodvN).<br/>
MATLAB bicubic downsampling is used. *#Scale* pixels are cropped during evaluation.

| Model | # Params. | Test on | DIV2K<sup>1</sup> | Set5| Set14 | BSD100 | Urban100 |
|--- |:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| MSRResNetx4 | 1.52M | RGB | 29.000 | 30.288 | 26.839 |26.247 | 24.622|
|  |   | Y  | 30.458 | 32.221 | 28.643 |27.596 |26.131 |

<sup>1</sup> DIV2K 0801 ~ 0900 validation images.