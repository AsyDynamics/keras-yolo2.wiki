## Tiny yolo
* Use pretrained weights
* Architecture: InputLayer, model_1, Conv2D(Detection), Reshape, InputLayer, Lambda
* Time: more than 11s (not accurate)
* Always get _Allocation of 37748736 exceeds 10% of system memory_
* Parameters:
Total params: 15,770,510 <br>
Trainable params: 15,764,398 <br>
Non-trainable params: 6,112 <br>

## MobileNet
* Get error, axes don't match array