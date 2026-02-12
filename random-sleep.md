# Description

The `random-sleep` module provides functions for creating randomized delays with various probability distributions. These functions are useful for creating more natural timing patterns in applications, simulations, and rate limiting scenarios where uniform delays would be too predictable.

## Key features

- **Multiple distribution support**: Create delays based on uniform, normal, exponential, and Pareto distributions
- **Easy integration**: Returns functions that can be used directly with existing code
- **Promise-based**: All functions return promises that resolve after the random delay
- **Flexible parameters**: Configurable parameters for each distribution type

## Technical specifications

All functions defined in `random-sleep` are available as named exports. `randomSleep()` is the default export.

```js
import {randomUniformSleep, randomNormalSleep, randomExpoSleep, randomParetoSleep, randomSleep} from 'time-queues/random-sleep.js';
```

# Random sleep functions

## randomUniformSleep(min, max)

Creates a function that returns a promise which resolves after a random delay from a uniform distribution.

- **Parameters**:
  - `min` (number): The minimum delay in milliseconds
  - `max` (number): The maximum delay in milliseconds
- **Returns**: A function that returns a `Promise` resolving after the random delay
- **TypeScript Support**: Includes TypeScript definitions for type safety

## randomNormalSleep(mean, stdDev, skewness = 0)

Creates a function that returns a promise which resolves after a random delay from a normal distribution.

- **Parameters**:
  - `mean` (number): The mean delay in milliseconds
  - `stdDev` (number): The standard deviation of the delay
  - `skewness` (number, optional): The skewness of the distribution (default is 0)
- **Returns**: A function that returns a `Promise` resolving after the random delay
- **TypeScript Support**: Includes TypeScript definitions for type safety

## randomExpoSleep(min, max, lambda)

Creates a function that returns a promise which resolves after a random delay from an exponential distribution.

- **Parameters**:
  - `min` (number): The minimum delay in milliseconds
  - `max` (number): The maximum delay in milliseconds
  - `lambda` (number): The rate parameter of the exponential distribution
- **Returns**: A function that returns a `Promise` resolving after the random delay
- **TypeScript Support**: Includes TypeScript definitions for type safety

## randomParetoSleep(min, alpha)

Creates a function that returns a promise which resolves after a random delay from a Pareto distribution.

- **Parameters**:
  - `min` (number): The minimum delay in milliseconds
  - `alpha` (number): The shape parameter of the distribution
- **Returns**: A function that returns a `Promise` resolving after the random delay
- **TypeScript Support**: Includes TypeScript definitions for type safety

## randomSleep(max, min = 0)

Creates a promise that resolves after a random delay from a uniform distribution.

- **Parameters**:
  - `max` (number): The maximum delay in milliseconds
  - `min` (number, optional): The minimum delay in milliseconds (default is 0)
- **Returns**: A `Promise` resolving after the random delay
- **TypeScript Support**: Includes TypeScript definitions for type safety

# Usage Instructions

To use the `random-sleep` module, import the desired functions and use them to create randomized delays:

```js
import {randomUniformSleep, randomNormalSleep, randomExpoSleep, randomParetoSleep, randomSleep} from 'time-queues/random-sleep.js';

// Create a random uniform sleep function between 1000-3000ms
const randomDelay = randomUniformSleep(1000, 3000);
await randomDelay(); // Waits 1000-3000ms

// Create a random normal sleep function with mean 2000ms and std deviation 500ms
const normalDelay = randomNormalSleep(2000, 500);
await normalDelay(); // Waits around 2000ms with some variation

// Use the direct function for simple cases
await randomSleep(5000); // Waits 0-5000ms

// Combine with existing sleep function
const customDelay = randomExpoSleep(0, 5000, 0.001); // Exponential distribution with lambda = 0.001 over 5000ms range
await customDelay(); // Waits with exponential distribution
```

# Troubleshooting

- **Unexpected delays**: Verify that the distribution parameters are appropriate for your use case
- **Invalid parameters**: Ensure that parameters for each distribution are valid (e.g., standard deviation should be positive)
- **Performance**: For high-frequency usage, consider caching generated delay functions instead of creating new ones repeatedly
- **Integration issues**: Make sure to `await` the returned promises when using the function-based approaches
