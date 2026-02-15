# Description

The `whenLoaded()` function is a utility that allows you to execute a callback function once the DOM has fully loaded. It helps manage functions that need to wait for the document to be ready before executing.

## Key features

- **Callback Management**: Supports multiple callbacks that can be queued and executed once the document is ready.
- **Automatic Handling**: Automatically detects if the document is already loaded and executes the callbacks immediately if so.
- **Event Listener**: Adds an event listener for the [load](https://developer.mozilla.org/en-US/docs/Web/API/Window/load_event) event if the document is not yet loaded, ensuring callbacks are executed at the right time.

## Technical specifications

`whenLoaded` is available as a named and default export.

```js
whenLoaded(fn);
```

- **Parameters**:
  - `fn`: The callback function to be executed once the DOM is fully loaded. It will be called with no arguments and the return value is ignored.
- **Return Value**: Returns `undefined`.
- **TypeScript Support**: The module includes TypeScript definitions for type safety.
- **Dependency**: Utilizes `ValueList` from `list-toolkit` for managing the callback queue.
- **Strict Mode**: The code is written in strict mode to avoid common JavaScript pitfalls.

# Usage instructions

To use the `whenLoaded()` function, import it into your project and pass your callback function as an argument. Here’s an example:

```js
import whenLoaded from 'time-queues/when-loaded.js';

whenLoaded(() => console.log('Document is fully loaded!'));
```

This will log a message to the console once the document is fully loaded.

# Troubleshooting

- **Callback Not Executing**: Ensure that the `whenLoaded()` function is called before the document is fully loaded. If it's called afterward, the callback will execute immediately.
- **Multiple Callbacks**: If multiple callbacks are registered, they will all execute in the order they were added once the document is ready. Ensure that the order of execution is as expected.

# See Also

- [whenDomLoaded()](./whenDomLoaded()) - DOM content loaded utility
- [defer()](./defer()) - Execute on next tick
- [Examples](https://github.com/uhop/time-queues/blob/master/examples/README.md) - Usage examples

