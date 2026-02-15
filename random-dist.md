# Description

_Since version 1.3.0._

The `random-dist` module provides functions for generating random numbers from various probability distributions. These functions are useful for creating randomized behavior in applications, simulations, and statistical sampling.

## Key features

- **Multiple distributions**: Support for uniform, normal, exponential, and Pareto distributions
- **Mathematical accuracy**: Implementation of standard statistical distribution formulas
- **Flexible parameters**: Configurable parameters for each distribution type
- **Pure JavaScript**: No external dependencies required

## Technical specifications

All functions defined in `random-dist` are available as named exports.

```js
import {uniform, normal, expo, pareto} from 'time-queues/random-dist.js';
```

# Distribution functions

## uniform(min, max)

Generate a random number from a uniform distribution.

- **Parameters**:
  - `min` (number): The minimum value of the distribution
  - `max` (number): The maximum value of the distribution
- **Returns**: A random number from the uniform distribution

## normal(mean, stdDev, skewness = 0)

Generate a random number from a normal (Gaussian) distribution.

- **Parameters**:
  - `mean` (number): The mean of the distribution
  - `stdDev` (number): The standard deviation of the distribution
  - `skewness` (number, optional): The skewness of the distribution (default is 0)
- **Returns**: A random number from the normal distribution

## expo(lambda)

Generate a random number from an exponential distribution.

- **Parameters**:
  - `lambda` (number): The rate parameter of the distribution
- **Returns**: A random number from the exponential distribution

## pareto(min, alpha)

Generate a random number from a Pareto distribution.

- **Parameters**:
  - `min` (number): The minimum value of the distribution
  - `alpha` (number): The shape parameter of the distribution
- **Returns**: A random number from the Pareto distribution

# Usage Instructions

To use the `random-dist` module, import the desired functions and use them to generate random numbers:

```js
import {uniform, normal, expo, pareto} from 'time-queues/random-dist.js';

// Generate a uniform random number between 0 and 10
const uniformValue = uniform(0, 10);

// Generate a normal random number with mean 50 and standard deviation 10
const normalValue = normal(50, 10);

// Generate an exponential random number with rate parameter 2
const expoValue = expo(2);

// Generate a Pareto random number with minimum 1 and shape parameter 3
const paretoValue = pareto(1, 3);
```

# Troubleshooting

- **Invalid parameters**: Ensure that distribution parameters are valid (e.g., standard deviation should be positive)
- **Unexpected results**: Verify that the correct distribution function is being used for your use case
- **Performance**: For high-frequency generation, consider caching distribution parameters or using more efficient algorithms for specific cases

# See Also

- [random-sleep](./random-sleep) - Randomized delays using these distributions
- [Scheduler](./Scheduler) - Time-based scheduling
- [Examples](https://github.com/uhop/time-queues/blob/master/examples/README.md) - Usage examples

