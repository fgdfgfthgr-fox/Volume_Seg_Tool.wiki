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

<img width="1597" height="978" alt="image" src="https://github.com/user-attachments/assets/b418bd9c-f0e6-4b18-a453-c9d7238c08a3" />

What we have here is a 160 x 160 x 48vx stack for visualising the network's output on the fly. This does not function as validation data.

# Configuration:
## Segmentation Mode
We stay at Semantic Mode as our data does not differentiate between different mitochondria.
## Workflows to enable
We tick training, validation and predict.
![workflow boxes](https://github.com/fgdfgfthgr-fox/Volume_Seg_Tool/assets/60460773/7b13d2a0-6362-4a33-b5a1-a174ace3cbf2)
## Dataset Information
Based on visual inspection of the data, a "Size to spot feature" of 1000 is selected. Since 30/7.5=4, we enter 4 for the "Z-resolution to XY-resolution ratio".

We do not have unsupervised learning sample, so we don't tick the "Enable Unsupervised Learning" option.
## Validation Settings
Don't need to touch anything here.
## Training Setting
We tick "Pairing positive and negative samples" since we do have large blank area in our training example.
The Training Duration can be left to short since it's just for demonstration. In most other times you want to set to long.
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

![terminal_output](https://github.com/fgdfgfthgr-fox/Volume_Seg_Tool/assets/60460773/fd2f5405-87a1-468a-9c11-49557b62aa2c)

The network has been created and is training. A web browser page should also automatically opens up for the Tensorboard, but if it doesn't, you could just open http://localhost:6006/ by yourself.

On Tensorboard, you should see figures like this:

![training stats](https://github.com/fgdfgfthgr-fox/Volume_Seg_Tool/assets/60460773/5959a41e-9131-4d5d-a74c-92b4fa2528f1)
![val stats](https://github.com/fgdfgfthgr-fox/Volume_Seg_Tool/assets/60460773/55347856-b60b-4461-a118-98fb0717e71f)

# Checkout the result
With default settings, the result will be saved as Datasets/result/Mask_image.tif
By opening it as a model in Microscopy Image Browser:

![output](https://github.com/fgdfgfthgr-fox/Volume_Seg_Tool/assets/60460773/08871fa0-0b3f-4c1c-a11a-e78530571b8e)

The segmentation is far from perfect, but that's because we only trained it for very limit amount of epochs. Train it for more epochs can greatly improve the result.