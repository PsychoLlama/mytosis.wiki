The data structures and merge algorithms implemented by Mytosis

Every CRDT is automatically assigned a uuid that starts with a constant denoting the CRDT type. For example `Register` types will always start the UUID string with `0`. This allows Mytosis to know what type of CRDT to expect, preventing malicious actors from corrupting the graph by resolving a `Register` instead of a `Record`, for example.

## [Register](https://github.com/PsychoLlama/mytosis/wiki/Register-CRDT)
> **Status:** relatively solid

The `Register` is a [LWW-E-Set](https://github.com/aphyr/meangirls#lww-element-set) with inline garbage collection.

```js
{
  type: 'RegisterExample@1',
  id: '<uuid>',
  clock: 1,
  value: {
    can: 'be any JSON data, nested or not.',
    disadvantages: [
      'The only way to update is to replace the current state',
    ],
  },
}
```

### Integrating Updates
- Validate `update` against the schema. If it fails, discard the update.
- If `update.clock < currentState.clock` then break. Our current state is newer.
- If `update.clock > currentState.clock` then replace `currentState` with `update`. Theirs is newer.
- If `update.clock == currentState.clock` then deterministically serialize both states and choose the lexicographically greater of the two.

The mechanics of deterministically serializing JSON isn't described here. See [the wiki page](https://github.com/PsychoLlama/mytosis/wiki/Register-CRDT) for more details.

## [Record](https://github.com/PsychoLlama/mytosis/wiki/Record-CRDT)
> **Status:** relatively solid

The `Record` combines registers into a predefined structure.
Similar to an `RegisterExample`, but with a patch-based merge strategy.

```js
{
  type: 'Record@1',
  id: '<uuid>',
  value: {
    field1: {
      // `.type` can be inferred by `RegisterExample` type.
      clock: 1,
      value: 'Actual value',
    },
    field2: {
      // All nested types are automatically wrapped in pointers.
      clock: 16,
      value: '<uuid>', // pointer to another type.
    },
  },
}
```

### Integrating Updates
- Validate `update` against the schema. If it fails, discard the update.
- For all fields on `update`
  - Call through to the field's `Register` merge function with `currentState[field]` and `update[field]`

Concurrent updates on separate fields merge together. Ideally it would detect concurrent conflicts and choose one chain over the other, but I haven't found a reliable way to do that without making space complexity unbounded.

## Map
> **Status:** speculative

`Map` is a variation of `Record`. It maps arbitrary keys to `Register` values. Objects are referenced by ID.

`Record` has the advantage of knowing all fields ahead of time. `Map` doesn't have that advantage. That poses a problem: `Map` suffers from unbounded space complexity because keys can never be truly deleted (otherwise the old value might pop up again - yay distributed systems).

Here are some ideas on how to combat unbounded growth:
- Say that deletes are unreliable and add a developer-configured GC boundary (e.g. delete tombstones after 45 days).
- Implement `Map` as an operation log and run log compaction every Nth operation on the historical items up to bound Y. Vulnerable to byzantine actors and drops writes from offline peers.
  - In the event of a conflict, deterministically choose one of the compacted states. You might be able to merge both initial states into a new map, but I'd need to think about it more.

## Document
> **Status:** speculative

A collaborative text document.

I haven't settled on an implementation, but my favorite so far is the Causal Tree (ordered trees where each leaf node is an operation - [reference](http://archagon.net/blog/2018/03/24/data-laced-with-history/)).

Beyond two or more people being able to edit text simultaneously, other features may be necessary:
- Cursor position tracking
- Undo/redo history
- Embedded metadata (e.g. a marker that says "this thing is an image with URL "abc")
- Merge-friendly state snapshots for quickly loading large documents

I need more use cases and experience to better balance the tradeoffs.

## List
> **Status:** dropped  
> No matter how I approached it, performance and space complexity suffered. I'm playing around with the idea of CouchDB-style views instead.

A linked list capable of storing infinite items and doing dynamic inserts/splicing.

The most difficult part of this is making the structure storage optimized.

```js
{
  type: 'ListExample@1',
  id: '<uuid>',
  value: {
    first: {
      clock: 1,
      value: '<uuid>',
    },
    // Everything in between is nebulous.
    last: {
      clock: 1,
      value: '<uuid>',
    },
  },
}
```

Ideally it would be keyed in a way the storage engine could infer order from the key structure. To be useful this needs to support cursor queries (aka pagination). If any part of the implementation requires a storage adapter to load the entire structure into memory, the usefulness is severely damaged. This should work with infinite sized lists.

```
QUERY {
  listId: '<uuid>',
  startKey: '<member-id>',
  endKey?: '<member-id>',
  limit: 30, // with default
  reverse?: true,
}
```

Historical note: I kept thinking about this. I didn't know of a way to implement it that wouldn't bleed into every other layer or couple tightly with a particular storage adapter. So I took a step back and rephrased the problem as one of Order Theory: I needed a totally ordered set of elements (where the "set" is interchangeable with `List` in this context). Rust's `std::cmp::Ord` trait came to mind. Instead of imperatively managing an order through a linked list, a comparison function could declaratively indicate if the element was greater or less than another. A little more mental wandering took me to CouchDB-style views which use a predefined string lexicographic comparison to form a totally ordered map and asks the developer to implement a function which converts elements to orderable strings.

So the problem shifted domains. Instead of building a `List` type, each element just needs an orderable string. On the other hand, now I need to implement CouchDB-style views... See [Paginated Lists](https://github.com/PsychoLlama/mytosis/wiki/Paginated-Lists) for more details.