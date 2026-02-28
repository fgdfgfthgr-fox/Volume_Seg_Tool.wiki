### How much training sample (and validation sample) do I need?
A general rule of thumb is that you should spend at least 4 hours of manual labeling to create your training and validation samples.

The ratio of Training to Validation sample (in terms of volumes, not the number of images) could be anywhere between 1:1 to 8:1. In fact, most of the times you don't need validation samples if you did take that long to create the training samples, since the network generated are small and heavy image augmentations prevent overfitting.

### It's running very slowly on my computer!
Are you using AMD graphic card on Windows? AMD uses ROCm backend which doesn't support Windows Yet. You should use Linux instead.

### 'Value 0 is less than minimum value 1.' Error
You forgot to press the 'Calculate Training Repeats and Epoches!' button.

### Running out of system memory during training/predicting
It happens if the file size of your dataset is larger than your system memory. Check the "Offload xxx dataset to disk" options in the WebUI can help.

Still, that require your each individual image to be smaller than your system memory.

### Can I delete these "zarr_preprocessed", "tiff_preprocessed" folders?
Yes you can. It just mean VST would needs to regenerate them again if needed.

### The dice score for contour stays at 0 during training!
This could happen if your "Base Channel Count" is set to be fewer than 8. The network does not have enough capacity to output both the object map and the contour map.

If your base channel is high and it still stays at 0, be patient, the contour learns much more slowly.

### "insufficient bit-depth in requested output type"
Did you not trained for long enough? This happens when the image in instance segmentation finds more than 65535 objects, which could be because the model is not sufficiently trained.