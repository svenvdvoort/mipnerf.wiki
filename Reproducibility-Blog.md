# Reproduction of NeRF in the Dark: High Dynamic Range View Synthesis from Noisy Raw Images
**Authors**: Eljo Dorrestijn  
Joris Kievits  
Sven van der Voort  
Jordy de Wit  
## Introduction
This blog shows what we have done to reproduce the work described in [NeRF in the Dark: High Dynamic Range View Synthesis from Noisy Raw Images](https://arxiv.org/pdf/2111.13679.pdf)[1] (later referred to as RawNeRF). Our final source code was forked from the implementation of MipNerf which was used in order to create RawNerf. Our goal is to reproduce RawNeRF and investigate how many training epochs are needed to get sufficient results. This documentation is to show you how to reproduce our work and shows the results of the study on training epochs.
## NeRF and RawNeRF
### 1. Neural Radiance Fields (NeRF)
The NeRF[2] algorithm represents a scene using a fully-connected (non-convolutional) deep network, whose input is a single continuous 5D coordinate (spatial location (x, y, z) and viewing direction (θ, φ)) and whose output is the volume density and view-dependent emitted radiance at that spatial location. Views can be synthesized by querying 5D coordinates along camera rays and using classic volume rendering techniques to project the output colors and densities into an image.
### 2. RawNeRF
RawNeRF takes NeRF and adjusts it so it can directly train on linear raw images. This preserves the scene's full dynamic range. The result of doing so allows for the reconstruction of scenes from extremely noisy images captured in near darkness. The algorithm was created by adjusting MipNeRF[3], which is a faster version of NeRF. The authors did so by allowing it to train on linear raw images and adjusting the activation function to an exponential function. 
## Reproduction
In order to reproduce the implementation of RawNeRF we have forked from the MipNeRF implementation and made the same adjustments to the code in order for it to be able to directly train on raw images. Originally we wanted to reproduce the results found in table 2 of the RawNeRF paper but the dataset used to create this was not available. Thus we opted to use the available data used by NeRF and convert these into raw images with random noise. With this new dataset, we researched how many epochs are necessary to create a sufficient reconstruction. The results in table 2 of the paper were obtained using 500k optimization steps. In order to verify if a reconstruction is sufficient, we use the PSNR, SSIM, and LPIPS scores. Calculating these scores is already present in the MipNeRF code so no additions were needed to obtain these scores.

## Dataset

## Results

## Conclusion

## How to run our implementation

# References
[1] Mildenhall, B., Hedman, P., Martin-Brualla, R., Srinivasan, P., & Barron, J. T. (2021). NeRF in the Dark: High Dynamic Range View Synthesis from Noisy Raw Images. arXiv preprint arXiv:2111.13679.  
[2] Mildenhall, B., Srinivasan, P. P., Tancik, M., Barron, J. T., Ramamoorthi, R., & Ng, R. (2020, August). Nerf: Representing scenes as neural radiance fields for view synthesis. In European conference on computer vision (pp. 405-421). Springer, Cham.  
[3] Barron, J. T., Mildenhall, B., Tancik, M., Hedman, P., Martin-Brualla, R., & Srinivasan, P. P. (2021). Mip-nerf: A multiscale representation for anti-aliasing neural radiance fields. In Proceedings of the IEEE/CVF International Conference on Computer Vision (pp. 5855-5864).