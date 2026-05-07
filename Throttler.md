# Description

_Since version 1.1.0._

`Throttler` is a utility class that paces operations based on a key. Despite the name, this is **rate-limiting / pacing**, not classical "drop excess" throttle. `Throttler` does not execute functions; it exposes `wait(key)` and the caller decides what to do once awaited. Because there is nothing for `Throttler` to drop, every call is honored — N rapid calls produce delays roughly `0, throttleTimeout, 2*throttleTimeout, …`, spacing the work out across time.

Use it when you need every operation to run but no faster than `throttleTimeout` apart per key — outbound API calls under a vendor rate cap, sequential database operations, anything where dropping a request is unacceptable.

If you want React/Lodash-style "fire-leading-edge-only-then-drop" semantics, wrap your callback with [throttle()](<./throttle()>) instead.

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
- `lastSeen`: A `Map<unknown, number>` tracking the next-slot timestamp per key. The stored value is "when the next call's slot opens," not "when the last call fired" — calls extend the queue forward by `throttleTimeout`.

### Instance getters

- `isVacuuming`: A boolean indicating whether the vacuum process is active.

### Instance methods

- `getLastSeen(key)`: Returns the next-slot timestamp for the key in milliseconds (or 0 if the key has never been seen). Note this is the projected-forward slot time, not the last-fire time.
- `getDelay(key)`: Reserves the next slot for the key and returns the delay in milliseconds before that slot opens. **Each call extends the per-key queue**: stored state advances by the returned delay, so the next call for the same key waits at least `throttleTimeout` past the slot just allocated.
- `wait(key)`: Returns a promise that resolves when this caller's slot for `key` opens. Internally calls `getDelay(key)` and sleeps. Every call is queued; none are dropped.
- `vacuum()`: Manually removes expired keys from the last-seen map.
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

- [throttle()](<./throttle()>) - Simple function-level throttling
- [LimitedQueue](./LimitedQueue) - Queue with concurrency control
- [Scheduler](./Scheduler) - Time-based scheduling
