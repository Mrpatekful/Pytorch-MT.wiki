Besides implementing the algorithm, my secondary objective was to create an accessible framework to test the method with different modules and hyperparameters. 

### Structure

There are 4 abstraction levels with numerous auxiliary and utility functions.

1. Components
2. Models
3. Modules
4. Experiments

#### Components

The lowest level building blocks of an experiment are the components. These are stable classes, which should only extended, but not modified in the future. An example for a component is the decoder part of a sequence-to-sequence model. 

***

#### Models

Models are the second lowest 

***

#### Modules


***

#### Experiments

##### Defining experiments