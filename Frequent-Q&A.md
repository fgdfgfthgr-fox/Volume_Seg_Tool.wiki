### How much training sample (and validation sample) do I need?
A general rule of thumb is that you should spend at least 4 hours of manual labeling to create your training and validation samples.

The ratio of Training to Validation sample could be anywhere between 1:1 to 8:1.

### It's running very slowly on my computer!
Are you using AMD graphic card on Windows? AMD uses ROCm backend which doesn't support Windows Yet. You should use Linux instead.