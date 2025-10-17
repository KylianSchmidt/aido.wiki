# aido.optimization_helpers module

### *class* aido.optimization_helpers.ContinuousParameter(parameter)

Bases: `Module`

#### *property* cost *: float*

#### *property* current_value *: Tensor*

#### forward()

Define the computation performed at every call.

Should be overridden by all subclasses.
:rtype: `Tensor`

#### NOTE
Although the recipe for forward pass needs to be defined within
this function, one should call the `Module` instance afterwards
instead of this since the former takes care of running the
registered hooks while the latter silently ignores them.

#### *property* physical_value *: float*

#### reset(parameter)

### *class* aido.optimization_helpers.OneHotEncoder(parameter)

Bases: `Module`

OneHotEncoder is a module that performs one-hot encoding on discrete values.

#### logits

A set of unnormalized, real-valued scores for each category. These logits
represent the model’s confidence in each category prior to normalization. They can take any
real value, including negatives, and are not probabilities themselves. Use the probabilities
property to convert the logits to probabilities.

* **Type:**
  torch.Tensor

TODO Restrict the learning rate of the logits since they converge much faster than Continuous parameters.

#### *property* cost *: Tensor*

Costs associated to each entry

#### *property* current_value *: Tensor*

Returns the probability Tensor

#### forward()

Passes the probabilities of each entry

* **Return type:**
  `Tensor`

#### *property* physical_value *: Tensor*

Returns the value of the highest scoring entry

#### *property* probabilities *: Tensor*

Probabilities for each entry

### *class* aido.optimization_helpers.ParameterModule(parameter_dict)

Bases: `ModuleDict`

#### adjust_covariance(direction, min_scale=2.0)

Stretches the box_covariance of the generator in the directon specified as input.
Direction is a vector in parameter space

#### *property* constraints *: Tensor*

A tensor of shape (P, 2) where P is the number of continuous parameters. In the second index,
the order is the same as in the ContinuousParameter class (min, max)

#### continuous_tensors()

* **Return type:**
  `Tensor`

#### *property* cost_loss *: Tensor*

#### *property* covariance *: ndarray*

#### current_values()

* **Return type:**
  `dict`

#### forward()

Define the computation performed at every call.

Should be overridden by all subclasses.
:rtype: `Tensor`

#### NOTE
Although the recipe for forward pass needs to be defined within
this function, one should call the `Module` instance afterwards
instead of this since the former takes care of running the
registered hooks while the latter silently ignores them.

#### items()

Return an iterable of the ModuleDict key/value pairs.

* **Return type:**
  `Iterable`[`Tuple`[`str`, [`OneHotEncoder`](../autoapi/aido/optimization_helpers/index.md#aido.optimization_helpers.OneHotEncoder) | [`ContinuousParameter`](../autoapi/aido/optimization_helpers/index.md#aido.optimization_helpers.ContinuousParameter)]]

#### physical_values(format='list')

* **Return type:**
  `list` | `dict`

#### *property* probabilities *: dict[str, ndarray]*

#### values()

Return an iterable of the ModuleDict values.

* **Return type:**
  `Iterable`[[`OneHotEncoder`](../autoapi/aido/optimization_helpers/index.md#aido.optimization_helpers.OneHotEncoder) | [`ContinuousParameter`](../autoapi/aido/optimization_helpers/index.md#aido.optimization_helpers.ContinuousParameter)]
