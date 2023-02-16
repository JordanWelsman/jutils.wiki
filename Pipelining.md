This sub-module contains classes designed to allow users to construct a pipeline from user-defined functions.

# `jutl.pipelining.InstructionPipeline()`

This class allows the user to construct a pipeline form user-defined functions.

## Usage

```python3
from jutl.pipelining import InstructionPipeline

# Example user-defined functions
def add_ten(num):
    return num + 10

def subtract_five(num):
    return num - 5

pipeline = InstructionPipeline(add_ten, subtract_five)

result = pipeline(20) # result = 25

```

## Arguments

| Argument     | Data type | Default | Description                                  |
| :----------: | :-------: | :-----: | :------------------------------------------- |
| `*functions` | objects   |         | _n_ Functions to construct the pipeline from |
| `name`       | string    | `None`  | Optional identifier to be given to pipeline  |

### `*functions`

This is a series of function objects passed directly to the pipeline class upon object instantiation. Passing multiple of the same object is permitted.

> **Note**
> You must ensure the passed functions' returns are compatible with each others' arguments.

## Accepted arguments

| Argument     | Required | Accepted values                |
| :----------: | :------: | :----------------------------- |
| `*functions` | :x:      | Any number of function objects |
| `name`       | :x:      | Any string                     |

## Returns

When called with parentheses and data passed, the pipeline object will compute the result of the data after passing through all functional elements of the pipeline. If called without parentheses, the pipeline will output its representation as its name with the number of functions in its pipeline.

## Side-effects

This function computes and returns the result of the input data having passed through the pipeline's functional components, thus its only side-effect is what it outputs if it is called with no parentheses.
