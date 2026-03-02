### How much training sample (and validation sample) do I need?
A general rule of thumb is that you should spend at least 3 hours of manual labeling to create your training and validation samples.

The ratio of Training to Validation sample (in terms of volumes, not the number of images) could be anywhere between 1:1 to 8:1. In fact, most of the time, validation samples are unnecessary if you spend that long creating the training samples, since the networks generated are small and heavy image augmentations prevent overfitting.

### It's running very slowly on my computer!
Please open an issue here. VST should be pretty fast as long as it's able to run.

### 'Value 0 is less than minimum value 1.' Error
You forgot to press the 'Calculate Training Repeats and Epochs!' button.

### Running out of system memory during training/predicting
It happens if the file size of your dataset is larger than your system memory. Check the "Offload xxx dataset to disk" options in the WebUI can help.

Still, that require your each individual image to be smaller than your system memory.

### Can I delete these "zarr_preprocessed", "tiff_preprocessed" folders?
Yes you can. It just mean VST would needs to regenerate them again if needed.

### "insufficient bit-depth in requested output type"
Did you not trained for long enough? This happens when the image in instance segmentation finds more than 65535 objects, which could be because the model is not sufficiently trained.

### I can't load the network I trained! (with UnpicklingError)
In the "Dataset Information" Tab you need to enter the exact same values for "Size to spot features" and "Z-resolution to XY-resolution ratio" as you entered while training the network. This will hopefully be easier in the next version.