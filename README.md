# JavaScript Object Event Binder

A tiny JavaScript utility that adds event-emitter-style `on()` and `emit()` methods to an existing object.

Use it to give plain objects a simple event interface without requiring them to inherit from Node.js `EventEmitter`.

## Usage

```js
import BindEvents from "./path-to-binder.js";

const user = {};

BindEvents(user);

user.on("updated", (record, source) => {
  console.log("User updated:", record, source);
});

user.emit("updated", { id: 42 }, "sync");
```

## API

- `BindEvents(object)` — attaches the event methods to the supplied object.
- `object.on(eventName, callback)` — registers a callback for an event.
- `object.emit(eventName, ...args)` — invokes the callbacks registered for that event and forwards the supplied arguments.

## Why use it?

It provides a minimal event pattern for objects that need to announce changes or coordinate behavior, while keeping their existing object shape and responsibilities.

## Project status

A small standalone utility. Check the source file for the current implementation details and integration requirements.
