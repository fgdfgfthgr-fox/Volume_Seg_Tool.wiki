This tool use a csv file for storing the parameters of image augmentations.

# What's image augmentation?
A technique to expand the variety of dataset.

When number (and size) of images to train the network are few, the network could over-fit on your training images, and have bad performance on images it didn't see before.

By apply various techniques including crop, flip, rotation and so on, you can generate many variations of your training images, which helps to overcome the over-fit issue.

# Available Settings:
![Augmentations CSV](https://github.com/fgdfgfthgr-fox/Volume_Seg_Tool/assets/60460773/b72311d1-fd97-489b-b31a-6eb5c712a9b5)


### Image Depth, Height and Width
This tool works by randomly cropping patches from your training images and feed those patches to the network.

These are the depth, height and width size of the cropped patches, in pixels. They should be smaller than the training image.

How big should you select, though? In my opinion it should be at least twice the size of the average size of your feature of interest. But larger is always better.

However large patch size consumes significantly more VRAM and are slower to train, so you shouldn't set it too large either.

### Vertical and Horizontal Flips
Self Explanatory.
Note the depth wise flip is not available at the moment.

### Rescaling (Zoom in or out)
Each cropped patch can be randomly scaled with range between Low Bound and High Bound. 

Note this won't affect the size of each cropped patches. It works by multiply the scale with the Image Depth, Height and Width parameters, crop a patch, then scale the cropped patch so it match the original Image Depth, Height and Width parameters.

Lower than 1 is zoom in, while higher than one is zoom out.

### Gaussian Blur
Apply 3D Gaussian blur. Its low bound and high bound refers to the range of sigma of the blur. While its value is the kernel size, higher than 3 could slow down augmentation process significantly.

### Adjust Contrast/Gamma/Brightness
Self Explanatory.

### Simulate Low Resolution
Simulate lower imaging resolution by down-sampling using nearest-neighbor interpolation and then up-sampling using cubic interpolation.

### Rotate xy/xz/yz
Rotate the image at xy/xz/yz plane respectively, with a random angle between Low Bound and High Bound.

Note if your images are anisotropic (depth resolution is different to xy resolution), you should not enable xz/yz plane rotation.

### Gradient Gamma/Contrast
Apply gamma or contrast adjustment to with a gradient pattern. From Low Bound at one (random) side of the image to High Bound at the opposite side of the image.

Used to simulate uneven staining throughout the sample.

### Salt And Pepper
Add [salt and pepper noise](https://en.wikipedia.org/wiki/Salt-and-pepper_noise).
The proportion of pixels affected are between Low Bound and High Bound.

### Label Blur and Contour Blur
Blur the Label and the contour Label. Please do not enable them as they have shown to be ineffective.