Besides implementing the algorithm, my secondary objective was to create an accessible framework to test the method with different modules and hyperparameters. 

## Structure

0. Utility
1. Model components
2. Models
3. Experiment modules
4. Experiments

***

### Model components

The lowest level building blocks of an experiment are the model components. An example for a component is the decoder part of a sequence-to-sequence model. These classes should be initialized through the configuration assembly mechanism, by declaring it in the interface attribute of the user class.

```python

class SeqToSeq(Model){

    interface = Interface(**{
        'encoder':    (0, Encoder),
        'decoder':    (1, Decoder)
    })
}

```

By registering an `Encoder` type object, the user class declares compatibility over any element of the `Encoder` inheritance hierarchy. The example interface attribute is snipped from the SeqToSeq type model, and the corresponding JSON configuration file would look like this.


```json
{
    "type": "SeqToSeq",
    "params": {
        "encoder":  {
            "type": "UnidirectionalRNNEncoder",
            "params": {
                "hidden_size": 100,
                "recurrent_type": "LSTM",
                "num_layers": 3,
                "optimizer_type": "Adam",
                "learning_rate": 0.01
            }
        }
    }
}
```

The `encoder` entry of the interface corresponds to the `encoder` entry in the JSON file. This way, the assembler can create the required entity, as a `UnidirectionalRNNEncoder`, with the given parameters. For more information this [page](https://github.com/Mrpatekful/nmt-BMEVIAUAL01/blob/master/configs/README.md) contains a detailed explanation of the assembler, and the required form of the JSON configuration file. For more information about the components, follow this [link](https://github.com/Mrpatekful/nmt-BMEVIAUAL01/blob/master/src/components/README.md).

***

### Models

Models are the cores of the experiment, which will be fitted to a given task during the training phase. Each experiment may contain a single or multiple instances of models, depending on the particular task. As an example the Unsupervised Machine Translation task, which I refer to in the introduction, has two different implementations in the API. The first `DividedCurriculumTranslation` contains a single instance of a model, while `MergedCurriculumTranslation` contains a reference to the model in the previous, and the current iteration as well. Similarly to the model components, models have to be defined in the interface of it's user class.

***

### Experiment modules

Experiment modules are optional building blocks for an experiment. These modules handle a given model, by applying it to a smaller subtask inside an experiment. An example of such a method is auto-encoding or regular translation, which can easily be generalized to a wider range of models. The main purpose of these modules is to increase code reuse. These type of classes are not part of the configuration assembly mechanism, so they must be instantiated manually.

***

### Experiments

Experiments represent a large scale task, which collect and handle all the required resources and models to solve a particular problem. In the current version of the API, the experiments package yield implementations of the Unsupervised Machine Translation problem. There abstract `UnsupervisedTranslation` class has two subclasses, `MergedCurriculumTranslation` and `DividedCurriculumTranslation`, which differ in the method of pre-translation. `MergedCurriculumTranslation` translates the batches 'on the fly', meaning the translation is preceded by the creation of the actual input for the translator module. In case of the `DividedCurriculumTranslation`, this step is already done in a translation phase, where the corpora is fully translated by the current translation module, so it can be fed to the model similarly to a regular supervised translation experiment.

***

### Utilities

There are several tools and methods for reading and preprocessing copora. Most of these classes are part of the assembly mechanism. When we define an experiment it is a key component to define the languages, which take part in the task. For this purpose `Language` object is a collection of information and resources, that are relevant for a specific language. It holds the vocabulary, embedding weights and the input pipelines. The experiment may query these input pipelines, depending on the currently desired mode (train, validation, test). Each mode has a different input pipeline, since at the current state of the API each input pipeline handles its own corpora. 

***

### Visualization and logging

The [model evaluation](https://github.com/Mrpatekful/nmt-BMEVIAUAL01/blob/master/model-evaluation.ipynb) jupyter notebook contains the visualization of experiment outputs. The `Analysis` object collects the model outputs from the provided directory, and merges them into a single object, that defines a specific way of visualizing the logged parameters. After retrieving the names of the logged parameters, it is possible to choose between train, validation, test or evaluation mode. Each mode yields different types of parameters, which are defined in the corresponding function of the experiment.

```python

DataLog({
       'translation_loss':     ScalarData,
       'auto_encoding_loss':   ScalarData,
}

```

For convenience, the data logs that are mutual for both language, are contained separately from the ones, that can be interpreted for a given language. The above example shows the usage of the wrapper objects, that hold the logging information, such as loss, alignment weights etc. In this particular case the `DataLog` objects has two metrics, both of them are `ScalarData` types, which can be visualized as a regular chart, where the number of epochs is the X axis, and the scalar value is Y axis. Each <Type>Data has its own defined way of visualizing their contained logs. The currently defined <Type>s are the following.

1. ScalarData
2. TextData
3. LatentStateData
4. AttentionData