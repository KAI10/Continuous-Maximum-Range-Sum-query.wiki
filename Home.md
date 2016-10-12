Welcome to the Continuous-Maximum-Range-Sum-query wiki!
# Prerequisite
This project uses [libspatialindex](https://libspatialindex.github.io/) for indexing. You have to download,build and install it to compile and run this project. Instructions can be found [here](https://github.com/libspatialindex/libspatialindex/wiki/1.-Getting-Started)

# Compile

Compilation can be done in 2 modes.

## Indexed mode
0. If commented, un-comment the line `#define INDEX 1` from **co_maxrs.cpp** and **event_handlers.h** 
1. Compile **buildAllTPRTrees.cpp**. Run `bash compile_tree`
2. Compile **co_maxrs.cpp** by running `bash compile`

## Non-Indexed mode
1. Comment out the line `#define INDEX 1` from **co_maxrs.cpp** and **event_handlers.h**
2. Compile **co_maxrs.cpp** by running `bash compile`

# Run

## Indexed mode
1. Run `./buildAllTPRTrees.out < fileName`. Here 'fileName' is the input file containing dataset. This should create some `.idx` and `.dat` files.
2. Run `./co_maxrs.out fileName` Here 'fileName' is the input file containing dataset.

## Non-Indexed mode
Just run `./co_maxrs.out fileName`