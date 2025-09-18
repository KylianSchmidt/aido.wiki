# aido.simulation_helpers module

### *class* aido.simulation_helpers.SimulationParameter(name, starting_value, current_value=None, units=None, optimizable=True, min_value=None, max_value=None, sigma=None, sigma_mode=None, discrete_values=None, probabilities=None, cost=None)

Bases: `object`

Base class for all parameters used in the simulation.

A simulation parameter represents a single variable that can be optimized
during the simulation process.

#### to_dict()

Convert to dictionary

Protected attributes are written to file as public attributes.

* **Return type:**
  `Dict`

#### *classmethod* from_dict(attribute_dict)

Create from dictionary

#### *property* current_value *: Any*

#### *property* optimizable *: bool*

#### *property* sigma *: float | None*

#### *property* probabilities *: List[float]*

#### *property* weighted_cost *: None | float*

### *class* aido.simulation_helpers.SimulationParameterDictionary(parameter_list=[])

Bases: `object`

Dictionary containing all the parameters used by the simulation.

## Attributes:

> parameter_list: List[Type[SimulationParameter]]
> parameter_dict: Dict[str, Type[SimulationParameter]]

Provides simple methods to easily write and read with the json format. Instances of this
class have the following methods, with additional options listed in the method’s docstring

> 1. Accessing the information stored in the class:

> > - Indexing as a list (in the same order as given during instantiation) or as a dict
> >   : using the parameter’s ‘name’. Also usable with list or dict comprehension.
> > - ‘to_dict’ returns a dict with the parameters also in a dict format. Alternatively,
> >   : it returns a dict of ‘SimulationParameter’ (same as indexing this class by ‘name’)
> >     if you add the keyword argument ‘serialized=False’.
> > - ‘to_json’ will write all data from this class to a specified .json file in a dict
> >   : format.
> > - ‘to_df’ returns a pd.DataFrame of your parameters. More options are listed in the
> >   : method’s docstring.
> > - ‘get_current_values’ returns all the current values of each parameter in a list or
> >   : dict format.
> > - ‘get_probabilities’ returns a dict whose values are the probabilities of each
> >   : discrete parameter. More information about the usage of probabilities for one-hot
> >     encoded parameters is listed in the docstring of SimulationParameter.
> 1. Instantiating this class from other objects:

> > - ‘from_dict’ instantiates this class from a nested dict, where each entry is the dict
> >   : representation of a SimulationParameter (which has a similar method)

> > > - ‘from_json’ instantiates this class from a json file. Specially useful in the combination
> > >   : with ‘to_json’ to transfer this class between programs.
> 1. Changing the information stored:
>    > - ‘update_current_values’ will change all the current values of the class provided a

>    > > simple dict [str, <update_value>].
>    > > - ‘update_probabilities’ does the same but with all the probabilities of the discrete

>    > > parameters of the class.
>    > > - ‘generate_new’ will return a new instance of this class with new current values for each

>    > > parameter
> 2. Properties:
>    > - ‘covariance’ returns a diagonal matrix with the ‘sigma’ of every continuous parameter.

>    > > - ‘metadata’ returns additional information about this class such as its creation time,

>    > the current iteration of the optimization process and user-defined descriptions.

#### to_dict(serialized=True)

Convert the parameter list to a dictionary.

* **Return type:**
  `Dict`[`str`, `Union`[[`SimulationParameter`](#aido.simulation_helpers.SimulationParameter), `Dict`]]
* **Parameters:**
  **serialized** (*bool* *,* *default=True*) – If True, returns a Dict of Dict by serializing each SimulationParameter.
  If False, returns a Dict of SimulationParameters, which is used by this class
  to allow dictionary-style access to the individual parameters.
* **Returns:**
  A dictionary where the keys are parameter names and the values are either
  serialized dictionaries or SimulationParameter objects.
* **Return type:**
  Dict[str, Union[[SimulationParameter](#aido.simulation_helpers.SimulationParameter), Dict]]

#### to_json(file_path)

Write the parameter list to a .json file

TODO Check for the existence of the file path or otherwise set as default to ../

#### to_df(df_length=1, include_non_optimizables=False, display_discrete='default', types='all', \*\*kwargs)

Convert parameter dictionary to a pd.DataFrame

* **Return type:**
  `DataFrame`
* **Parameters:**
  * **(****int****)** (*df_length*)
  * **(****bool****)** (*include_non_optimizables*) – df. Defaults to False.
  * **(****Literal****)** (*display_discrete*) – 
    - ‘default’: Simply write the current value of the Parameter (default)
    - ’as_probabilities’: Write the probability of each category (from the list of available
      : discrete parameter).
    - ’as_one_hot’: Write the current value as a one-hot encoded array. All categories are set
      : to zero except for the ‘current_value’ which is set to one.
        Ref. [https://pytorch.org/docs/stable/generated/torch.nn.functional.one_hot.html](https://pytorch.org/docs/stable/generated/torch.nn.functional.one_hot.html)
  * **(****str****)** (*types*) – all parameters, continuous only those with no ‘discrete_values’ and discrete only
    those with ‘discrete_values’.
  * **kwargs** (*Additional keyword arguments to be passed to the pd.DataFrame constructor.*)
* **Returns:**
  A pandas DataFrame containing the current parameter values.

#### get_current_values(format='dict', include_non_optimizables=False, display_discrete='default', types='all')

* **Return type:**
  `Union`[`List`, `Dict`]

#### get_probabilities()

* **Return type:**
  `dict`[`str`, `List`[`float`]]

#### update_current_values(current_values_parameter_dict)

#### update_probabilities(probabilities_dict)

#### *property* sigma_array *: ndarray*

Diagonal matrix with the standard deviation of each continuous parameter

#### *property* covariance *: ndarray*

Get the current covariance matrix. If no covariance was set, it defaults
to the ‘sigma_array’ squared (covariance matrix with no correlations).

#### *property* metadata *: Dict[str, int | str | List]*

#### *classmethod* from_dict(parameter_dict)

Create an instance from dictionary
TODO Make sure it is a serialized dict, not a dict of SimulationParameters

#### *classmethod* from_json(file_path)

Create an instance from a .json file

#### generate_new(rng_seed=None, discrete_index=None, scaling_factor=1.0)

Generates a new set of values for each parameter.

Generates new values bounded by specified minimum and maximum values for float
parameters. For discrete parameters, the new value is randomly chosen from the
list of allowed values.

* **Parameters:**
  * **rng_seed** (*int* *or* *None* *,* *optional*) – Seed for the random number generator. If an integer is provided,
    the random number generator is initialized with that seed to ensure
    reproducibility. If None, a pseudo-random seed is generated.
  * **discrete_index** (*int* *or* *None* *,* *optional*) – Optional indexing of the discrete parameters categories to ensure
    that a certain category is represented. If ‘discrete_index’ >
    len(parameter.discrete_values), random sampling is used. Otherwise
    the chosen value is parameter.discrete_values[‘discrete_index’].
  * **scaling_factor** (*float* *,* *default=1.0*) – Factor to scale the covariance matrix by when generating new values.
