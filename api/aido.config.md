# aido.config module

### *class* aido.config.AIDOConfig(optimizer=<factory>, surrogate=<factory>, simulation=<factory>, scheduler=<factory>)

Bases: `object`

Sub-classes:

Optimizer:
: optimizer.lr: float = 0.02 (>0)
  optimizer.batch_size: int = 512
  optimizer.n_epochs: int = 40

Surrogate:
: surrogate.n_epoch_pre: int = 24
  surrogate.n_epochs_main: int = 40

Simulation:
: simulation.generate_scaling: float = 1.2 (>0)
  simulation.sigma: float = 1.5 (>0)
  simulation.sigma_mode: str = “flat” (or “scale”)

Scheduler:
: scheduler.training_num_retries: int = 20
  scheduler.training_delay_between_retries: int | float = 60 (in seconds)

#### as_dict()

* **Return type:**
  `Dict`

#### from_dict(new_dict)

#### *classmethod* from_json(file_path)

#### get_key(key)

## Inputs

key: str = dot-separated name

* **returns:**
  subclass name, key

#### get_value(key)

* **Return type:**
  `Any`

#### optimizer *: [`OptimizerConfig`](../autoapi/aido/config/index.md#aido.config.OptimizerConfig)*

#### scheduler *: [`SchedulerConfig`](../autoapi/aido/config/index.md#aido.config.SchedulerConfig)*

#### set_value(key, value)

#### simulation *: [`SimulationConfig`](../autoapi/aido/config/index.md#aido.config.SimulationConfig)*

#### surrogate *: [`SurrogateConfig`](../autoapi/aido/config/index.md#aido.config.SurrogateConfig)*

#### to_json(file_path)

### *class* aido.config.OptimizerConfig(lr=0.02, batch_size=512, n_epochs=40)

Bases: `object`

#### batch_size *: `int`* *= 512*

#### lr *: `float`* *= 0.02*

#### n_epochs *: `int`* *= 40*

### *class* aido.config.SchedulerConfig(training_num_retries=20, training_delay_between_retries=60)

Bases: `object`

#### training_delay_between_retries *: `int` | `float`* *= 60*

#### training_num_retries *: `int`* *= 20*

### *class* aido.config.SimulationConfig(generate_scaling=1.2, sigma=1.5, sigma_mode='flat')

Bases: `object`

#### generate_scaling *: `float`* *= 1.2*

#### sigma *: `float`* *= 1.5*

#### sigma_mode *: `str`* *= 'flat'*

### *class* aido.config.SurrogateConfig(n_epoch_pre=24, n_epochs_main=40)

Bases: `object`

#### n_epoch_pre *: `int`* *= 24*

#### n_epochs_main *: `int`* *= 40*
