# aido.plotting module

### *class* aido.plotting.Plotting

Bases: `object`

#### *class* FWHM(x, y, height=0.5)

Bases: `object`

Class for computing Full Width at Half Maximum (or other height) for a given (x, y) curve.

* **No-index:**

#### add_to_axis(ax, color='k', linestyles='--', \*\*kwargs)

Add two vertical lines at the x-intersection to represent the FWHM.

* **Return type:**
  `Axes`
* **Parameters:**
  * **ax** (*matplotlib.pyplot.Axes*) – Axes on which to add the vertical lines
  * **color** (*str*)
  * **linestyles** (*str*)
* **Returns:**
  ax: matplotlib.pyplot.Axes

#### *property* values

* **Returns:**
  float
  : Width of the distribution (FWHM)

  - x_left
    : x-intersection at the left edge
  - x_right
    : x-intersection at the right edge
  - height
    : Absolute height used for computing the peak
* **Return type:**
  - width
* **Return type:**
  tuple

#### optimizer_loss(results_dir='./results/', optimizer_loss_dir='/loss/optimizer')

Plot the optimizer loss over epochs and save the figure if fig_savepath is provided.

* **Return type:**
  `DataFrame`
* **Parameters:**
  * **None****)** (*fig_savepath* *(**str* *|* *os.PathLike* *|*)
  * **os.PathLike** (*results_dir* *(**str* *|*)
  * **optional****)** (*Results directory. Defaults to "./results/"*)
  * **os.PathLike****)** (*optimizer_loss_dir* *(**str* *|*)
* **Returns:**
  df_loss (pd.DataFrame): DataFrame with the optimizer loss at each iteration

#### parameter_evolution(results_dir='./results/', parameter_dir='/parameters/')

Plots the evolution of all simulation parameters along with their respective “sigma”.

* **Return type:**
  `Tuple`[`DataFrame`, `ndarray`]
* **Parameters:**
  * **os.PathLike** (*parameter_dir* *(**str* *|*) – Defaults to “<results_dir>/plots/parameter_evolution”. If None, the figure will not be saved.
  * **optional****)** (*The directory path where the SimulationParameterDictionaries*) – Defaults to “<results_dir>/plots/parameter_evolution”. If None, the figure will not be saved.
  * **os.PathLike**
  * **optional****)**
  * **os.PathLike** – are stored (.json files). Defaults to “<results_dir>/parameters”.
  * **optional****)** – are stored (.json files). Defaults to “<results_dir>/parameters”.
* **Returns:**
  Tuple(pd.DataFrame, np.ndarray): A Tuple containing the DataFrame with all parameters provided by the
  : optimizer after each iteration, and the simulation sampling standard deviation (2D array).

#### *classmethod* plot(plot_types='all', results_dir='./results/')

Plot the evolution of variables of interest over the Optimization process.

* **Parameters:**
  * **List****[****str****]** (*plot_types* *(**str* *|*) – 

    It can be a string or a list of strings. If “all” is specified, it will
    generate all available plots. Available methods:
    > [“parameter_evolution”, “optimizer_loss”, “simulation_samples”]
  * **optional****)** (*The types* *of* *plots to be generated.*) – 

    It can be a string or a list of strings. If “all” is specified, it will
    generate all available plots. Available methods:
    > [“parameter_evolution”, “optimizer_loss”, “simulation_samples”]
* **Returns:**
  * None
  * *TODO Clean up this class and do not repeat the reading of files all the time*

#### probability_evolution(results_dir='./results/', parameter_dir='/parameters')

#### simulation_samples(results_dir='./results/', parameter_dir='/parameters/', sampled_param_dict_filepath='/task_outputs/iteration=\*/validation=False')

Generate a DataFrame of simulation parameters and their values.

This method collects simulation parameters and their values for each iteration
and task, organizing them into a DataFrame.

* **Return type:**
  `Tuple`[`DataFrame`, `ndarray`]
* **Parameters:**
  * **fig_savepath** (*str* *or* *os.PathLike* *or* *None* *,* *optional*) – Path to save the generated plot.
    Defaults to “./results/plots/simulation_samples”.
  * **sampled_param_dict_filepath** (*str* *or* *os.PathLike* *,* *optional*) – Path to the sampled parameter dictionary files.
    Defaults to “./results/task_outputs/simulation_task\*”.
  * **parameter_dir** (*str* *,* *optional*) – Where the parameters are stored in the results folder.
    Defaults to ‘parameters’.
* **Returns:**
  * *pd.DataFrame* – DataFrame containing the simulation parameters.
  * *np.ndarray* – Array of sigma values.

### Notes

TODO: Check for files dynamically in case b2luigi changes directory names
due to changes in the b2luigi.Parameters of the SimulationTasks.

### aido.plotting.percentage_type(value)

Checks if a float lies between [0, 1]

* **Return type:**
  `float`
