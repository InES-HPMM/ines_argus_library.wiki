# Documentation of InES Argus library

## Description of the library

This library is a C wrapper for the **Nvidia Argus library**. It makes it possible to quickly put a camera into operation and thus speeds up the development process. Within a short time video can be recorded in the h264 Format or frame buffers can be read out for further processing. It is also possible to operate several cameras synchronously. Due to abstraction, only a few function calls are required for an executable program.

## Installation
1. Install the Tegra Multimedia API with jetpack.
1. Clone this repository
1. Step into the repository and change to the ines_lib directory `cd ines_lib`
1. To install the ines_argus wrapper, run the create.sh script `./create.sh`. This will, create the wrapper library and copy it to `/usr/lib/` . The coresponding header file is in the current folder.
1. Now the library can be included by any c application.

## Concept of the library

The concept of how to use the library can be found under the following link.

[[concept|concept]]


## Function description

A description of all externally accessible functions can be found under the following link.

[[functions|functions]]

## Examples of how to use the library

To see how the library can be used, you can have a look at the examples in the folder examples. To compile the examples run the compile.sh script `./compile.sh`. Further information regarding examples can be found at the following link

[[examples|examples]]
