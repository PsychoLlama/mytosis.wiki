# Mytosis Redesign
The framework is undergoing the world's slowest redesign. I'll try to keep progress visible here on the wiki.

## Design Goals
- Add support for more than one type of CRDT in the graph (e.g. text documents).
- Require databases to define a schema.
- Replace read & write APIs with bulk-only implementations.

## Stretch Goals
- Add support for ordered lists of unbounded size (CouchDB-style views).
- Distinguish reads from subscriptions so memory doesn't grow unbounded.

## Progress Log
This should probably be a blog instead.

### Dec 14th, 2019
I just came out of a deep rabbit hole researching operation logs as a potential replacement for the LWW-E-Set, aka the `Register`. Theoretically it would allow foreign key constraints and true node deletion. The rabbit hole ended when I realized operation log compaction implied classical global consistency. Still, it was useful knowledge.

I'm currently experimenting with [Isabelle](https://isabelle.in.tum.de/), a machine-checked proof assistant. I hope to formally prove that types and migrations won't break the Strong Eventual Consistency guarantees of CRDTs. Otherwise the whole premise of my redesign is broken :see_no_evil: 