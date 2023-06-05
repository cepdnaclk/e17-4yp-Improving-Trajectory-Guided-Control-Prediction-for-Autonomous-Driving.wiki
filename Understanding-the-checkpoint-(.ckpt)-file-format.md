# .ckpt format

- A ".ckpt" file is commonly associated with other deep learning frameworks like TensorFlow and PyTorch Lightning. 
- These frameworks often use the ".ckpt" extension to save **model checkpoints**
- This can include the model parameters and additional information such as **optimiser state, training progress, and other metadata**.

***

- TCP model’s checkpoint files have the following,
![image](https://github.com/cepdnaclk/e17-4yp-Improving-Trajectory-Guided-Control-Prediction-for-Autonomous-Driving/assets/55336369/319235f5-cf0e-4d5e-a860-9bf2c5815a13)

## Dictionary variables,
1. epoch
> Which contains the epoch number that this checkpoint has been made
![image](https://github.com/cepdnaclk/e17-4yp-Improving-Trajectory-Guided-Control-Prediction-for-Autonomous-Driving/assets/55336369/41a64f90-80f1-4683-ac4e-8729bd02781f)


2. global_step
> The "global_step" typically refers to a variable that keeps track of the global step or iteration number during training. The global step is typically incremented after each mini-batch or batch update during training. It helps to keep track of the progress of the training process and provides a consistent reference point when saving and loading models or monitoring training statistics.
![image](https://github.com/cepdnaclk/e17-4yp-Improving-Trajectory-Guided-Control-Prediction-for-Autonomous-Driving/assets/55336369/6b3061c8-34f2-4b03-b5b3-c11e847915c6)


3. pytorch-lightning_version
> Pytorch lightning version.

4. state_dict
> In PyTorch, the learnable parameters (i.e. weights and biases) of a torch.nn.Module models are contained in the model’s parameters (accessed with model.parameters()). A state_dict is simply a Python dictionary object that maps each layer to its parameter tensor.
![image](https://github.com/cepdnaclk/e17-4yp-Improving-Trajectory-Guided-Control-Prediction-for-Autonomous-Driving/assets/55336369/fa28083c-3fb0-4e4f-8d9c-03f2c0ca9c23)

5. callbacks
> Save the model periodically by monitoring a quantity. Every metric logged with log() or log_dict() in LightningModule is a candidate for the monitor key. For more information, see Checkpointing.
> After training finishes, use best_model_path to retrieve the path to the best checkpoint file and best_model_score to retrieve its score.
![image](https://github.com/cepdnaclk/e17-4yp-Improving-Trajectory-Guided-Control-Prediction-for-Autonomous-Driving/assets/55336369/fb5c80e3-cdb3-4827-9980-214fe369f36d)

6. optimizer_states 
> In a CKPT file, the "optimizer_states" typically refers to the state of the optimizer during training. The optimizer state includes information such as the values of the optimizer's internal variables, momentum buffers, and any other necessary parameters that the optimizer uses to update the model's parameters.

7. lr_schedulers
> [This](https://analyticsindiamag.com/building-robust-models-with-learning-rate-schedulers-in-pytorch/#:~:text=Pytorch%20learning%20rate%20scheduler%20is,the%20model%20architecture%20and%20parameters.&text=Learning%20rate%20in%20any%20modeling,be%20declared%20with%20utmost%20care.) document provides a good idea about learning rate schedulers.
![image](https://github.com/cepdnaclk/e17-4yp-Improving-Trajectory-Guided-Control-Prediction-for-Autonomous-Driving/assets/55336369/7432e912-9823-4f81-b34c-86c1c519d431)

