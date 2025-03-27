### How much training sample (and validation sample) do I need?
A general rule of thumb is that you should spend at least 4 hours of manual labeling to create your training and validation samples.

The ratio of Training to Validation sample (in terms of volumes, not the number of images) could be anywhere between 1:1 to 8:1. In fact, most of the times you don't need validation samples if you did take that long to create the training samples, since the network generated are small and heavy image augmentations prevent overfitting.

### It's running very slowly on my computer!
Are you using AMD graphic card on Windows? AMD uses ROCm backend which doesn't support Windows Yet. You should use Linux instead.

### 'Value 0 is less than minimum value 1.' Error
You forgot to press the 'Calculate Training Repeats and Epoches!' button.