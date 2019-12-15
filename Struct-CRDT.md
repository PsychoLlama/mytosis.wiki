# Struct
Composes the [Register](https://github.com/PsychoLlama/mytosis/wiki/Register-CRDT) into a structure of predefined fields enforced by the type system.

## Structure
```js
{
  id: string,
  fields: {
    [string]: Register,
  },
}
```
The merge function accepts another struct, applying the merge function on each register for all fields.

Struct IDs should always be prefixed with the number `1`.

## Methods
The struct exposes a single mutation: `.patch()`. For all fields, call `.set(...)` on the register.

## Delta tracking
To produce a map delta, find all registers which report a change, adding them to a new map of the same ID. The product is the minimal delta.