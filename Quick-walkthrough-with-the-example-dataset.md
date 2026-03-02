It would be easier to understand the whole workflow with a demonstration.

After installing this repository, you should notice several files already present in the Datasets folder, named as image.tif and Labels_image.tif. 

Here, I am going to demonstrate how to train the network with the image files in the Datasets/train folder, validate the training process with the image files in the Datasets/val folder, and predict the mitochondria from images in the Datasets/predict folder.

# The example dataset
[Microscopy Image Browser](https://mib.helsinki.fi/index.html) is the recommended tool for annotating and viewing data.

The example dataset is a scale down version of the [Kasthuri++ Mitochondria Segmentation Dataset](https://casser.io/connectomics/). Mitochondria annotations of the dense mammalian neuropil from somatosensory cortex, acquired using serial section electron microscopy (ssEM).

The original dimension is 1463 × 1613 × 85vx (train) and 1334 × 1553 × 75vx (validation) with a resolution of 3 × 3 × 30nm per voxel. However, we are using a scaled-down version of it with a resolution of 7.5 × 7.5 × 30nm per voxel.

Training Data:

![training data](https://github.com/fgdfgfthgr-fox/Volume_Seg_Tool/assets/60460773/fd757d43-577c-413b-900a-08024c3787e5)

Validation Data:

![val data](https://github.com/fgdfgfthgr-fox/Volume_Seg_Tool/assets/60460773/360009e1-0c98-448c-86f2-93896bb3e068)

You might have noticed the image.tif in the predict folder is exactly the same as the image.tif in the val folder. This is fine as this dataset is only for example purpose.

Mid-visualiser Data:

<img src="https://github.com/user-attachments/assets/8b143755-20e3-4d14-8f83-9257c76a18d5" />

What we have here is a 144 x 144 x 40vx stack for visualising the network's output on the fly. This does not function as validation data.

# Configuration:
## Segmentation Mode
We stay at Semantic Mode as our data does not differentiate between different mitochondria.
## Workflows to enable
We tick training, validation and predict.
![workflow boxes](https://github.com/fgdfgfthgr-fox/Volume_Seg_Tool/assets/60460773/7b13d2a0-6362-4a33-b5a1-a174ace3cbf2)
## Dataset Information
Based on visual inspection of the data, a "Size to spot feature" of 100 is selected. Since 30/7.5=4, we enter 4 for the "Z-resolution to XY-resolution ratio".

Note: **Remember these values!** If you ever want to use the trained model again, you will need to enter the same values for "Size to spot features" and "Z-resolution to XY-resolution ratio" that you entered during training.

We do not have unsupervised learning sample, so we don't tick the "Enable Unsupervised Learning" option.
## Validation Settings
Don't need to touch anything here.
## Training Setting
We tick "Pairing positive and negative samples" since we do have large blank area in our training example.
The Training Duration can be left to short since it's just for demonstration. In most other times you want to set to medium to long.
## Calculate Training Repeats and Epoches!
Click on this button before continue.
## Model Architecture
Don't need to touch anything here.
## Visualising training progress on the fly
Tick the "Enable Visualisation" Box as we want to use the Mid-visualiser Data.
## Save Trained Model
Remember to set the model filename and path.

**You don't need to touch the rest of settings as they are already configured for this example dataset.**

# Start Workflow
Click the "Start Workflow" button at the bottom of the GUI.

You would not see anything happen in the GUI, but your terminal should show something like this:

<img src="https://github.com/user-attachments/assets/8a3f83a7-ac81-48bb-8ff5-3b12ab6f1f7c" />

The network has been created and is training. A web browser page should also automatically opens up for the Tensorboard, but if it doesn't, you could just open http://localhost:6006/ by yourself.

On Tensorboard, you should see figures like this:

<img src="https://github.com/user-attachments/assets/1b60280a-1620-4eb3-ae9d-ed1de0a9ee26" />
<img src="https://github.com/user-attachments/assets/e02d4bb6-90eb-4952-8cd0-c54727686c60" />

# Checkout the result
With default settings, the result will be saved as Datasets/result/Mask_image.tif
By opening it as a model in Microscopy Image Browser:

<img src="https://github.com/user-attachments/assets/67b0657c-a9c3-4809-a284-00d944dc54a8" />

The segmentation is not perfect, but that's because we only trained it for very limit amount of epochs. Setting the Training Duration to medium to long can significantly improve the result by giving more time for learning rate to go down.