# aido.training module

### aido.training.pre_train(model, dataset, n_epochs)

Pre-train the Surrogate Model using a three-stage process.

This function performs pre-training in three stages with different
batch sizes and learning rates to ensure stable convergence.

* **Parameters:**
  * **model** ([*Surrogate*](../autoapi/aido/index.md#aido.Surrogate)) – The surrogate model to pre-train.
  * **dataset** ([*SurrogateDataset*](../autoapi/aido/index.md#aido.SurrogateDataset)) – The dataset to use for training.
  * **n_epochs** (*int*) – Number of epochs to train in each stage.

### aido.training.training_loop(reco_file_paths_dict, reconstruction_loss_function, constraints=None)
