Besides implementing the algorithm, my secondary objective was to create an accessible framework to test the method with different modules and hyperparameters. 

### Structure

0. Utility
1. Components
2. Models
3. Modules
4. Experiments

#### Components

The lowest level building blocks of an experiment are the components. These are stable classes, which should only be extended, but not modified in the future. An example for a component is the decoder part of a sequence-to-sequence model. Components should be initialized through the configuration assembly mechanism, by declaring it in the interface.
Although, this page contains a detailed explanation of the assembler, and the required form of the JSON configuration file

***

#### Models

Models are the second lowest 

***

#### Modules


***

#### Experiments

##### Defining experiments