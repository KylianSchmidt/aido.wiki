# aido.scheduler module

### *class* aido.scheduler.SimulationTask(\*args, \*\*kwargs)

Bases: `AIDOTask`

#### iteration *= <luigi.parameter.IntParameter object>*

#### validation *= <b2luigi.core.parameter.BoolParameter object>*

#### simulation_task_id *= <luigi.parameter.IntParameter object>*

#### num_simulation_tasks *= <luigi.parameter.IntParameter object>*

#### num_validation_tasks *= <luigi.parameter.IntParameter object>*

#### start_param_dict_filepath *= <luigi.parameter.PathParameter object>*

#### results_dir *= <luigi.parameter.PathParameter object>*

#### requires()

Require OptimizationTask (N-1)

#### output()

Task outputs

* **Return type:**
  `Generator`

#### run()

Workflow:
1. Generate a new set of parameters based on the previous iteration
2. Start geant4 simulations using the ‘interface.simulate’ method provided by the user

* **Return type:**
  `None`

### *class* aido.scheduler.ReconstructionTask(\*args, \*\*kwargs)

Bases: `AIDOTask`

#### iteration *= <luigi.parameter.IntParameter object>*

#### validation *= <b2luigi.core.parameter.BoolParameter object>*

#### num_simulation_tasks *= <luigi.parameter.IntParameter object>*

#### num_validation_tasks *= <luigi.parameter.IntParameter object>*

#### start_param_dict_filepath *= <luigi.parameter.PathParameter object>*

#### results_dir *= <luigi.parameter.PathParameter object>*

#### requires()

Require I SimulationTasks, runnable in parallel

* **Return type:**
  `Generator`

#### output()

Define the output files for the task based on the validation parameter.

* **Return type:**
  `Generator`

#### run()

Run the reconstruction process. The type of processing depends on the validation flag.

* **Return type:**
  `None`

### *class* aido.scheduler.OptimizationTask(\*args, \*\*kwargs)

Bases: `AIDOTask`

This Task requires n=’num_simulation_tasks’ of StartSimulationTask before running. If the output of
this Task exists, then it will be completely skipped.
When running, it calls the user-provided ‘interface.merge()’ and ‘interface.reconstruct()’ methods. The
output of the later is passed to the Surrogate/Optimizer.

#### iteration *= <luigi.parameter.IntParameter object>*

#### num_simulation_tasks *= <luigi.parameter.IntParameter object>*

#### num_validation_tasks *= <luigi.parameter.IntParameter object>*

#### results_dir *= <luigi.parameter.PathParameter object>*

#### output()

Only return output if not the root Task

* **Return type:**
  `Generator`

#### requires()

Starts the Reconstruction Tasks for regular reconstruction and for validation (the latter only
if ‘num_validation_tasks’ > 0).

* **Return type:**
  `Generator`

#### create_reco_path_dict()

* **Return type:**
  `Dict`

#### run()

For each root file produced by the simulation Task, start a container with the reconstruction algorithm.
Afterwards, the parameter dictionary used to generate these results are also passed as output

* **Return type:**
  `None`

Current parameter dict is the main parameter dict of this iteration that was used to generate the
: simulations. It is fed to the Reconstruction and Surrogate/Optimizer models as input

Updated parameter dict is the output of the optimizer and is saved as the parameter dict of the
: next iteration (becoming its current parameter)

Next parameter dict is the location of the next iteration’s parameter dict, if already exists, the
: whole Tasks is skipped. Otherwise, the updated parameter dict is saved in this location

### aido.scheduler.start_scheduler(parameters, user_interface, simulation_tasks, max_iterations, threads, results_dir, validation_tasks=0, \*\*kwargs)
