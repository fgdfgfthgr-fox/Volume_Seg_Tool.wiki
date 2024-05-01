# Introduction
After Starting the GUI, you should see a page like this:
![Overview](https://github.com/fgdfgfthgr-fox/Volume_Seg_Tool/assets/60460773/951b9972-08b9-4fbf-a985-1c3ce1cf9760)

This is the main interface for the tool, where all the configurations will be performed.

Some of the settings are explained in the GUI already, this page only covers those don't have an explanation.
# Segmentation Mode
Semantic: The segmentation goal is to predict a class label for every pixel, where the two possible labels are foreground object(s) and background.
For example, the foreground object is mitochondria, and the background is everything else, all the mitochondria will get the same label.

Instance: The segmentation goal is to predict a class label for every pixel, and also distinguishes between different instances of the same class.
For example, different mitochondria in an image get different label.

This tool does not support segmenting multiple different types of object at once. If there is a need for that, user should try separate their task into multiple smaller tasks.
# Workflows to enable
Training: Train a network using the training dataset.

Validation: Use a Validation Dataset to evaluate the network during training.

Test: Similar to Validation, but only run once after the model has finished training.

Predict: Use a (trained) network to predict the label of the predict dataset.

Note that if the validation is not enabled, the script will use train dataset loss to determine when to reduce the learning rate.

# Training Settings
## Batch Size
The number of samples to learn at once. Larger often trains faster and give more accurate results, but require more VRAM.

In most of cases, a batch size of 1 is sufficient. As a rule of thumb, if you have more than 12GB of VRAM, you can consider increase it to 2.

If you are using residual architecture, it's better to leave it as 1 as there has been report where higher batch size could degrade performance in this architecture.

## Maximal Number of Epochs
The number of epochs which the network will be trained for, the larger it is, the longer the training takes.
An epoch is done when all samples from the dataset are processed once.

## Train Multiplier (Repeats)
Because a validation epoch is performed after each training epoch, if there's only a few training images, the validation can become unnecessarily frequent and slowdown the overall training process.

Hence, you can set Train Multiplier to a higher value to reduce the frequency of validation.

## Enable Tensorboard Logging
If enabled, all the important stats during training will be recorded onto Tensorboard, a visualization tool.

Tensorboard will also be automatically activates when the training starts.

## Dataset Mode
Determines the format required for the manual image labels for training.
![sparse vs full labels](https://github.com/fgdfgfthgr-fox/Volume_Seg_Tool/assets/60460773/7251201a-367e-4070-9005-647ee67c4223)

Fully Labelled: value of 0 is the background, value of 1 is the foreground.

Sparsely Labelled: value of 0 is unlabelled, value of 1 is foreground, value of 2 is background.

Note: Sparsely Labelled data is unsupported in Instance Segmentation Mode.

## Width of contour (outward)
This setting only appear in instance segmentation mode. It determines the width of the contour between objects in the generated contour maps. 

It's default to 1, but if the image has very high resolution, it's safe to increase it to 2 for better performance. You should check what the cached contour map in the "generated_contour_maps" folder look like, to determine the suitable value.

Same data:

![contourwidth1](https://github.com/fgdfgfthgr-fox/Volume_Seg_Tool/assets/60460773/b2dd3fff-dcef-4a6d-83b7-eb6328a9f417)
Width = 1

![contourwidth2](https://github.com/fgdfgfthgr-fox/Volume_Seg_Tool/assets/60460773/335f331e-7374-49e5-94f0-5af50406dd80)
Width = 2

# Validation and Test Settings
## Dataset Mode
Same as Training Settings

# Predict Settings
## Height and Width of each Patch (px)
Since the image can be big, feeding the entire image into the network can have unrealistic VRAM demand.
So, it will get cropped into several (potentially) overlapping smaller images. The final results will be stitched together from predictions of these smaller images.
This is the height and width of patches the prediction image will be cropped to. In pixels.
## Depth of each Patch (px)
The depth of patches the prediction image will be cropped to. In pixels.
## Expansion in Height and Width for each Patch (px)
The additional gain in height and width of the patches. In pixels. Helps smooth out borders between patches.

The actual height and width of each patch is hw_size + 2 * hw_overlap. Same goes for depth.
## Expansion in Depth for each Patch (px)
Same as above but for depth.
## Enable Test-Time Augmentation for xy dimension
![pipeline](https://github.com/fgdfgfthgr-fox/Volume_Seg_Tool/assets/60460773/7ec0fd6c-48d1-434d-9e5c-660fd73f99ac)

If enabled, will horizontally and vertically flip the prediction image and generate 4 copies (original, h fliped, v fliped, h+v fliped)

These augmented images are then passed into the model. The output probability maps are applied via the corresponding reverse transformation and combined.

Can increase prediction accuracy at the expense of 4x time taken for prediction. (which is generally worth it)

# Model Architecture
How the network will be structured, in most of case UNetBasic or UNetResidualBottleneck should be sufficient.

Different architecture works better for different kinds of dataset. But we do not know which one would be the best for you without you trying out all of them yourself.

(WIP: More explanation)

# Csv File for Data Augmentation Settings
Path to the file which containing all the parameters for data augmentation.
