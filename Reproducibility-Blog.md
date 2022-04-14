# Reproduction of NeRF in the Dark: High Dynamic Range View Synthesis from Noisy Raw Images
**Authors**: Eljo Dorrestijn, Joris Kievits, Sven van der Voort and Jordy de Wit  
## Introduction
This blog shows what we have done to reproduce the work described in NeRF in the Dark: High Dynamic Range View Synthesis from Noisy Raw Images[1] (later referred to as RawNeRF). Using the reproduction we will verify if the findings shown in the paper can be replicated and also investigate how many epochs are necessary for the network to give a sufficient result. Before we go into those results however, we will discuss what RawNeRF is and the necessary background on NeRF. Consequently, our reproduction steps are outlined, along with the difficulties we faced. Also results are presented and compared to the contributions of RawNeRF from which conclusions and ideas for future work are drawn.
## NeRF and RawNeRF
### 1. Neural Radiance Fields (NeRF)
The NeRF[2] algorithm attempts to represent a 3D scene using a fully-connected (non-convolutional) deep network that models light rays bouncing off the objects in the scene. The model input is a single continuous 5D coordinate (spatial location (x, y, z) and viewing direction (θ, φ)) whose output is the volume density and view-dependent emitted radiance at that spatial location. Views can be synthesized by querying 5D coordinates along camera rays and using classic volume rendering techniques to project the output colors and densities into an image.
### 2. RawNeRF
RawNeRF takes NeRF and adjusts it so it can directly be trained on linear raw images. This preserves the full dynamic range of the input images. This preservation allows for maximum post-processing flexibility, letting users modify exposure, white balance, and tonemapping during scene generation. Figure 1 shows the pipeline difference between the two algorithms. The algorithm was created by adjusting a special implementation of Neural Radiance Fields called MipNeRF[3]. MipNeRF is a version of NeRF where the authors used anti-aliased conical frustums instead of rays, this reduced the objectionable aliasing artifacts and improved the ability to represent fine details. On top of this, it also performs 7% faster than NeRF did. The results presented in the RawNeRF paper show that it outperforms MipNeRF and many state of the art denoisers, especially for darker scenes. They show this using the peak signal-to-noise ratio (PSNR) and structural similarity index measure (SSIM), a metric for denoising performance and reconstruction performance respectively.


[[https://github.com/svenvdvoort/mipnerf/blob/main/images/image7.png]]

## Reproduction
Just like the original paper, we base our implementation of RawNeRF on the codebase of MipNeRF which is publicly available (https://github.com/google/mipnerf). Our implementation including utility scripts can be found on a fork of the MipNeRF repository (https://github.com/svenvdvoort/mipnerf).
In order to convert MipNeRF to RawNeRF we followed the same steps outlined in the RawNeRF paper. This meant we had to change the following aspects of the code:  
The number of input channels were adjusted to take in the four channels of a raw image instead of the three channels used with a processed image.
The activation function was adjusted from a sigmoid to an exponential function. Using the exponential function results in parameterizing linear radiance values better.
Some dependencies were updated to run the code.
The configuration parameters,with which to model is trained, were updated to match the parameters used in the RawNeRF paper.
The image loading was altered to accommodate the new raw image format.
The original RawNeRF paper mentions the enormous computational power it takes to train and evaluate the neural network. Training a single scene takes roughly 3 hours using a 32-core Google Cloud TPU instance. Through the Google TPU Research Cloud program we were provided with temporary free access to 5 instances of 8-core Google Cloud TPU. This expanded our capabilities to investigate RawNeRF significantly compared to our own laptops. We spend a large amount of time on setting up the TPU environment and automating parts of the training process. Scripts for this can be found in our codebase.

## Experiments
Using our reproduced version of RawNeRF, we investigate if the results presented in the paper can be replicated. Besides this research, we try to find out how many training steps are necessary to reach a sufficient result and compare this to the MipNeRF implementation. As mentioned before both algorithms are very resource intensive so figuring out how soon training could be stopped is extremely valuable.

## Dataset
In the RawNeRF paper a real world dataset is used with images taken with an iPhone X and saved as 12-bit raw images. Sadly, we were not able to obtain the raw images that were used in their paper. For this reason, we decided to use the synthetic dataset that was also used in the paper. This dataset has eight different blender scenes with 400 rgb images of 800x800 resolution and corresponding metadata on the position of the image. The images are split up into three parts, 200 for training, 200 for testing and 100 for validation. 
For our reproduction, we reduce the dataset to only contain images with a reduced resolution containing only a single scene in order to speed up the training process and minimize compute costs. In order to still get a good understanding of how well the network performs, we use two sizes for our reduced images, namely 50x50 and 100x100. 
Before the rgb images can be used by the RawNeRF network, they first need to be unprocessed into raw images. To unprocess the images we use the method described in [4]. This method is also used in the RawNeRF paper. This method can be trained on a set of raw images and learn weights so that the unprocessed images are similar to the original images. However, we are not able to do so as we do not have access to the images used in the RawNeRF paper. For this reason, we chose to use the default weights in the unprocess method.
In order to evaluate the raw image output, we use the process method also described in [4] to process the raw images back to an rgb color space. Then we subtract this image from an image with maximal values for each color channel and afterwards use tonemapping to get our result.

## Results
Figures 2a and 2b show the PSNR scores for the small resolution dataset for MipNeRF and RawNeRF respectively. 
[[https://github.com/svenvdvoort/mipnerf/blob/main/images/image9.png]]

Figures 3a and 3b show the PSNR scores for the large resolution dataset for MipNeRF and RawNeRF respectively. 
[[https://github.com/svenvdvoort/mipnerf/blob/main/images/image1.png]]

Figures 4a and 4b show the SSIM scores for the small resolution dataset for MipNeRF and RawNeRF respectively. 
[[https://github.com/svenvdvoort/mipnerf/blob/main/images/image2.png]]

Figures 5a and 5b show the SSIM scores for the large resolution dataset for MipNeRF and RawNeRF respectively. 
[[https://github.com/svenvdvoort/mipnerf/blob/main/images/image4.png]]

Figures 6a and 6b show the loss during training for the small dataset for MipNeRF and RawNeRF respectively.
[[https://github.com/svenvdvoort/mipnerf/blob/main/images/image5.png]]

Figures 7a and 7b show the loss during training for the small dataset for MipNeRF and RawNeRF respectively.
[[https://github.com/svenvdvoort/mipnerf/blob/main/images/image4.png]]

Figure 8: Gifs of the processed results of RawNeRF trained on the 100x100 dataset. The color and depth outputs are shown respectively.


<img src="https://github.com/svenvdvoort/mipnerf/blob/main/images/image6.gif" width="250" height="250" />
[[https://github.com/svenvdvoort/mipnerf/blob/main/images/image8.gif]]


## Discussion
The results shown in the section above suggest that MipNeRF performs slightly better than our implementation of RawNeRF on both of the created datasets. Figures 2 and 3 show that the average PSNR scores are higher for MipNeRF than RawNeRF, the same holds for the SSIM scores shown in Figures 4 and 5. A potential explanation for this could be that the raw images used to train RawNeRF with, in our case have little to no noise, which is something RawNeRF handles better than MipNeRF according to the RawNeRF paper. Another reason could be that the small size of the images compared to the images in the original paper negatively affects RawNeRF.

As for the study on how many epochs are necessary to train the networks, the graphs in the results section show that ~100k training steps is enough to train on both of our datasets for both of the models. The loss graphs shown in Figures 6 and 7 also corroborate this as they show a rapid decline before 100k training steps and start to converge around roughly 150k training steps. The network might take longer to converge when the images in the dataset are more noisy. Another factor that could have an influence is the image sizes used to train on, even though for both of our datasets the convergence happens around the same point, bigger images could need more epochs to get a sufficient result.

## Future Research
In this research we only touched upon a simple scene consisting of LEGO bricks with very little changes in color or detail. Further investigating how the number of required training steps changes depending on the scene can thus provide more insight on a general guideline on this matter. In the case of the color variation the same scene could be used but have each lego block be a different color instead of the same yellow bricks.

## Conclusion
In this blog we have discussed the NeRF in the Dark: High Dynamic Range View Synthesis from Noisy Raw Images paper and our reproduction of said paper. Using this reproduction we attempted to replicate the paper’s results and investigated how many training steps are necessary to train the model sufficiently. We did so by testing this on two dataset sizes; 50x50 images and 100x100 images. Our implementation of RawNeRF is outperformed by MipNeRF on these two datasets. The experiments also showed that both datasets converged around the same amount of training steps, namely roughly 100k steps.

# References
[1] Mildenhall, B., Hedman, P., Martin-Brualla, R., Srinivasan, P., & Barron, J. T. (2021). NeRF in the Dark: High Dynamic Range View Synthesis from Noisy Raw Images. arXiv preprint arXiv:2111.13679.  
[2] Mildenhall, B., Srinivasan, P. P., Tancik, M., Barron, J. T., Ramamoorthi, R., & Ng, R. (2020, August). Nerf: Representing scenes as neural radiance fields for view synthesis. In European conference on computer vision (pp. 405-421). Springer, Cham.  
[3] Barron, J. T., Mildenhall, B., Tancik, M., Hedman, P., Martin-Brualla, R., & Srinivasan, P. P. (2021). Mip-nerf: A multiscale representation for anti-aliasing neural radiance fields. In Proceedings of the IEEE/CVF International Conference on Computer Vision (pp. 5855-5864).