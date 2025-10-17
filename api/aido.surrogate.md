# aido.surrogate module

### *class* aido.surrogate.NoiseAdder(n_time_steps, betas=(0.0001, 0.02))

Bases: `Module`

#### forward(x, t)

x: (B, C, H, W)
t: (B, 1)
z: (B, C, H, W)
x_t: (B, C, H, W)

### *class* aido.surrogate.Surrogate(num_parameters, num_context, num_targets, num_reconstructed, initial_means, initial_stds, n_time_steps=50, betas=(0.0001, 0.02))

Bases: `Module`

Surrogate model class and the surrogate model training function, given a dataset consisting of events.
The surrogate model itself can be very simple. It is just a feed-forward model but used as a diffusion model.

#### betas

Tuple containing the start and end beta values for the diffusion process.

* **Type:**
  Tuple[float]

#### t_is

Tensor containing time steps normalized by the number of time steps.

* **Type:**
  torch.Tensor

#### forward(parameters, context, reconstructed, time_step)

Forward pass of the model. Concatenates the input features and passes them through the network.

#### to(device=None)

Moves the model and its buffers to the specified device.

#### create_noisy_input(x)

Adds noise to a tensor for the diffusion process.

#### sample_forward(parameters, context)

Samples from the model in a forward pass using the diffusion process.

#### train_model(surrogate_dataset, batch_size, n_epochs, lr)

Trains the surrogate diffusion model using the provided dataset.

#### apply_model_in_batches(dataset, batch_size, oversample=1)

Applies the model to the dataset in batches and returns the results.

#### apply_model_in_batches(dataset, batch_size, oversample=1)

Apply the model to the given dataset in batches.

* **Return type:**
  `Tensor`
* **Parameters:**
  * **dataset** ([*SurrogateDataset*](../autoapi/aido/surrogate/index.md#aido.surrogate.SurrogateDataset)) – The dataset to apply the model to.
  * **batch_size** (*int*) – The size of each batch.
  * **oversample** (*int* *,* *optional*) – The number of times to oversample the dataset, by default 1.
* **Returns:**
  The surrogate model’s predictions.
* **Return type:**
  torch.Tensor

### Notes

In most cases, the resulting tensor with sampled data is not of importance,
as the main value lies in the trained model weights.

#### create_noisy_input(x, scale=1.0)

Add gaussian noise to a tensor.

Scale the noise with ‘scale’, by default the noise is N(0, 1).

* **Return type:**
  `Tuple`[`Tensor`, `Tensor`, `Tensor`]
* **Parameters:**
  * **x** (*torch.Tensor*) – The input tensor to which noise will be added.
  * **scale** (*float* *,* *default=1.0*) – The scale factor for the noise.
* **Returns:**
  - The noisy tensor
  - The noise added to the input tensor
  - The time steps used for generating the noise
* **Return type:**
  Tuple[torch.Tensor, torch.Tensor, torch.Tensor]

#### forward(parameters, context, targets, reconstructed, time_step)

When sampling forward, ‘parameters’ has only one entry, therefore it is broadcast to
the shape of ‘context’.

#### sample_forward(parameters, context, targets)

* **Return type:**
  `Tensor`

#### to(device=None)

Move and/or cast the parameters and buffers.

This can be called as

#### to(device=None, dtype=None, non_blocking=False)

#### to(dtype, non_blocking=False)

#### to(tensor, non_blocking=False)

#### to(memory_format=torch.channels_last)

Its signature is similar to `torch.Tensor.to()`, but only accepts
floating point or complex `dtype`s. In addition, this method will
only cast the floating point or complex parameters and buffers to `dtype`
(if given). The integral parameters and buffers will be moved
[`device`](../autoapi/aido/surrogate/index.md#aido.surrogate.Surrogate.device), if that is given, but with dtypes unchanged. When
`non_blocking` is set, it tries to convert/move asynchronously
with respect to the host if possible, e.g., moving CPU Tensors with
pinned memory to CUDA devices.

See below for examples.

#### NOTE
This method modifies the module in-place.

* **Parameters:**
  * **device** (`torch.device`) – the desired device of the parameters
    and buffers in this module
  * **dtype** (`torch.dtype`) – the desired floating point or complex dtype of
    the parameters and buffers in this module
  * **tensor** (*torch.Tensor*) – Tensor whose dtype and device are the desired
    dtype and device for all parameters and buffers in this module
  * **memory_format** (`torch.memory_format`) – the desired memory
    format for 4D parameters and buffers in this module (keyword
    only argument)
* **Returns:**
  self
* **Return type:**
  Module

Examples:

```default
>>> # xdoctest: +IGNORE_WANT("non-deterministic")
>>> linear = nn.Linear(2, 2)
>>> linear.weight
Parameter containing:
tensor([[ 0.1913, -0.3420],
        [-0.5113, -0.2325]])
>>> linear.to(torch.double)
Linear(in_features=2, out_features=2, bias=True)
>>> linear.weight
Parameter containing:
tensor([[ 0.1913, -0.3420],
        [-0.5113, -0.2325]], dtype=torch.float64)
>>> # xdoctest: +REQUIRES(env:TORCH_DOCTEST_CUDA1)
>>> gpu1 = torch.device("cuda:1")
>>> linear.to(gpu1, dtype=torch.half, non_blocking=True)
Linear(in_features=2, out_features=2, bias=True)
>>> linear.weight
Parameter containing:
tensor([[ 0.1914, -0.3420],
        [-0.5112, -0.2324]], dtype=torch.float16, device='cuda:1')
>>> cpu = torch.device("cpu")
>>> linear.to(cpu)
Linear(in_features=2, out_features=2, bias=True)
>>> linear.weight
Parameter containing:
tensor([[ 0.1914, -0.3420],
        [-0.5112, -0.2324]], dtype=torch.float16)

>>> linear = nn.Linear(2, 2, bias=None).to(torch.cdouble)
>>> linear.weight
Parameter containing:
tensor([[ 0.3741+0.j,  0.2382+0.j],
        [ 0.5593+0.j, -0.4443+0.j]], dtype=torch.complex128)
>>> linear(torch.ones(3, 2, dtype=torch.cdouble))
tensor([[0.6122+0.j, 0.1150+0.j],
        [0.6122+0.j, 0.1150+0.j],
        [0.6122+0.j, 0.1150+0.j]], dtype=torch.complex128)
```

#### train_model(surrogate_dataset, batch_size, n_epochs, lr)

Train the Surrogate Diffusion model.

The training loop includes noise addition as part of the diffusion process.

* **Return type:**
  `float`
* **Parameters:**
  * **surrogate_dataset** ([*SurrogateDataset*](../autoapi/aido/surrogate/index.md#aido.surrogate.SurrogateDataset)) – The dataset containing the training data.
  * **batch_size** (*int*) – The size of each training batch.
  * **n_epochs** (*int*) – The number of training epochs.
  * **lr** (*float*) – The learning rate for the optimizer.
* **Returns:**
  The final training loss value.
* **Return type:**
  float

#### update_best_surrogate_loss(loss)

* **Return type:**
  `bool`

### *class* aido.surrogate.SurrogateDataset(input_df, parameter_key='Parameters', context_key='Context', target_key='Targets', reconstructed_key='Reconstructed', device='cpu', means=None, stds=None, normalize_parameters=False)

Bases: `Dataset`

Dataset class for the Surrogate model

TODO: Accommodate for discrete parameters

#### filter_infs_and_nans(df)

Removes all events that contain infs or nans.

* **Return type:**
  `DataFrame`

#### normalize_features(target, index)

Normalize a feature using stored means and standard deviations.

* **Return type:**
  `Tensor` | `ndarray`
* **Parameters:**
  * **target** (*torch.Tensor* *or* *np.ndarray*) – The feature to normalize.
  * **index** (*int*) – Index indicating the feature type:
    - 0: Parameters
    - 1: Context
    - 2: Targets
* **Returns:**
  The normalized feature.
* **Return type:**
  torch.Tensor or np.ndarray

#### unnormalize_features(target, index)

Convert normalized features back to their original scale.

* **Return type:**
  `Tensor` | `ndarray`
* **Parameters:**
  * **target** (*torch.Tensor* *or* *np.ndarray*) – The normalized features to convert back.
  * **index** (*int*) – Index indicating the feature type:
    - 0: Parameters
    - 1: Context
    - 2: Targets
* **Returns:**
  The unnormalized features in their original scale.
* **Return type:**
  torch.Tensor or np.ndarray

### aido.surrogate.ddpm_schedules(beta1, beta2, n_time_steps)

Returns pre-computed schedules for DDPM sampling, training process.

* **Return type:**
  `dict`[`str`, `Tensor`]
