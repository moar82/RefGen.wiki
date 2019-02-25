Here we explain the notation of the  **DetectionResults **files.  This is useful when we use the Simulation Mode.

## Naming convention.

RefGen generates two **DetectionResults ** files, using the following naming convention:

Suppose that you execute RefGen in simulation mode with the following parameters:

`java -jar RefGen.jar config.prop 0 jsoup`

Performs simulated refactoring using parameters in file `config.prop`

DetectionResults in <number of run> for <antipattern type>.ini

<number of run> is **0**, and represent the second parameter (after the configuration file ) when executing RefGen.

And this file is the anti-pattern's detection results **before** refactoring.

It also generates the file:
DetectionResults in results-<number of run> for Blob
This file contains the anti-pattern's detection results **after** refactoring.

## Notation

Here we show an example of a **DetectionResults **file

![alt text][exampleSAD]
[exampleSAD]: https://github.com/moar82/RefGen/raw/master/src/common/images/sad_blob_example.png "Example DetectionResults"