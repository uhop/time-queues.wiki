# Description

_Since version 1.1.0._

`Throttler` is a utility class that limits the rate at which operations can be performed based on a key. It ensures that operations with the same key are spaced out by a minimum time interval, preventing excessive resource usage and rate limiting issues.

Usually `Throttler` is used to control the frequency of API calls, database operations, or any resource-intensive tasks that need to be limited to prevent overloading systems or hitting rate limits.

## Key features

- **Key-Based Throttling**: Throttle operations based on unique keys.
- **Configurable Timeouts**: Set custom throttle intervals and handling for first-time keys.
- **Automatic Cleanup**: Periodically removes expired keys to prevent memory leaks.
- **Async Support**: Provides promise-based methods for waiting until a key is available.

## Technical specifications

`Throttler` is available as a named and default export.

```js
const throttler = new Throttler({
  throttleTimeout: 1000,
  neverSeenTimeout: 0,
  vacuumPeriod: 3000
});
```

### Constructor parameters

- `options`: An optional object containing the following properties:
  - `throttleTimeout`: The minimum time in milliseconds between operations with the same key. Default is 1000ms (1 second).
  - `neverSeenTimeout`: The delay in milliseconds for keys that have never been seen before. Default is 0ms (no delay for first-time keys).
  - `vacuumPeriod`: The interval in milliseconds at which expired keys are removed from memory. Default is `throttleTimeout * 3`.

### Instance properties

- `throttleTimeout`: The minimum time in milliseconds between operations with the same key.
- `neverSeenTimeout`: The delay in milliseconds for keys that have never been seen before.
- `vacuumPeriod`: The interval in milliseconds at which expired keys are removed from memory.
- `lastSeen`: A `Map` tracking last seen times per key.

### Instance getters

- `isVacuuming`: A boolean indicating whether the vacuum process is active.

### Instance methods

- `getLastSeen(key)`: Returns the timestamp in milliseconds when the key was last seen, or 0 if the key has never been seen.
- `getDelay(key)`: Calculates and returns the delay in milliseconds before the key can be used again. This also updates the last seen time for the key.
- `wait(key)`: Returns a promise that resolves after waiting for the appropriate delay for the key.
- `vacuum()`: Removes expired keys from memory.
- `startVacuum()`: Starts the automatic vacuum process. Returns the throttler instance.
- `stopVacuum()`: Stops the automatic vacuum process. Returns the throttler instance.

## Usage instructions

To use the `Throttler` class, import it into your project and create an instance:

```js
import Throttler from 'time-queues/Throttler.js';

// Create a throttler with default settings
const throttler = new Throttler();

// Create a throttler with custom settings
const apiThrottler = new Throttler({
  throttleTimeout: 2000, // 2 seconds between calls with the same key
  neverSeenTimeout: 500, // 500ms delay for first-time keys
  vacuumPeriod: 10000 // Clean up expired keys every 10 seconds
});

// Example: Throttling API calls
async function fetchUserData(userId) {
  // Wait until we can make a request for this user ID
  await apiThrottler.wait(userId);

  // Now we can make the API call
  const response = await fetch(`https://api.example.com/users/${userId}`);
  return response.json();
}

// Example: Checking delay without waiting
function canProcessImmediately(resourceId) {
  const delay = apiThrottler.getDelay(resourceId);
  return delay === 0;
}

// Example: Manual control of the vacuum process
apiThrottler.stopVacuum(); // Stop automatic cleanup
// ... do some operations ...
apiThrottler.vacuum(); // Manually clean up expired keys
apiThrottler.startVacuum(); // Restart automatic cleanup
```

# Troubleshooting

- **Memory Usage Growing**: If memory usage is increasing over time, ensure that the vacuum process is running (`isVacuuming` should be `true`). You might need to decrease the `vacuumPeriod` to clean up expired keys more frequently.
- **Operations Not Being Throttled**: Check that you're using the same key for operations that should be throttled together. Different keys will be throttled independently.
- **First-Time Operations Being Delayed**: If you don't want first-time operations to be delayed, ensure that `neverSeenTimeout` is set to 0.
- **Throttling Too Aggressive**: If operations are being throttled too aggressively, decrease the `throttleTimeout` value to allow more frequent operations.

# See Also

- [throttle()](./throttle()) - Simple function-level throttling
- [LimitedQueue](./LimitedQueue) - Queue with concurrency control
- [Scheduler](./Scheduler) - Time-based scheduling
- [Examples](https://github.com/uhop/time-queues/blob/master/examples/README.md) - Usage examples

