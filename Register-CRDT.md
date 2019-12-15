# Register
The Mytosis `Register` CRDT is a rather simple LWW-E-Set with inline garbage collection. Conflicts are handled in the merge function using a deterministic sort function.

The register is used to model a single, mutable variable containing arbitrary JSON.

It supports a single mutation, `.set(...)`, which replaces the entire state.

Causality is tracked with a monotonically increasing unsigned integer. For sequential updates, the merge function chooses the update with the highest clock value. For conflicts, the merge function will turn the JSON values into a deterministic string choosing the lexically larger value.

## Structure
```js
type JsonValue =
  | string
  | number
  | boolean
  | Array<JsonValue>
  | { [string]: JsonValue }

{
  clock: 0,
  value: JsonValue,
}
```

## Conflicts
Because conflicts are handled in the merge function, they're under a great deal more scrutiny. The handler must implement commutativity, associativity, and idempotence.

To demonstrate conflict handling, consider two conflicts:
```js
// update_1
{
  clock: 1,
  value: {
    field: [1, 2, 3],
  },
}

// update_2
{
  clock: 1,
  value: [{
    value: 'completely different json',
  }],
}
```

To deterministically resolve a winner, we do a string comparison on both values and choose the lesser of the two. If they are identical, this isn't a conflict, it's a duplicate (and thus it doesn't matter which wins).

Luckily most JSON deterministically stringifies, with the exception of objects. Instead of stringifying the object, we preprocess the value into a tuple array sorted by key:
```js
// input
{
  c: 'value',
  a: 'value',
  b: 'value',
}

// output
[
  ['a', 'value'],
  ['b', 'value'],
  ['c', 'value'],
]
```

As a concrete example, this is how a JSON object would be serialized:
```js
// input
{
  string: 'value',
  boolean: true,
  number: 5,
  list: [1, 2, 3],
}

// output
'[["boolean",true],["list",[1,2,3]],["number",5],["string","value"]]'
```

## Delta tracking
Set a boolean flag indicating whether the register has changed, and expose a way to clear it. If the incoming update is old or a losing conflict and can be discarded, don't set the flag. If the incoming update is new or a winning conflict, set the flag to `true`.

## Possible features
A mode for deletions emulating an MC-Set for even/odd deletion semantics.