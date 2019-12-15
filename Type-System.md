# Mytosis type bindings
In order to create a new CRDT you have to define a type, then construct a new instance of that type.

Each type can be migrated. When the database receives a value from an old version, it's live-migrated to the latest version before being processed.

> **Note:** this is all very much a work in progress.

## Syntax
```js
import { createSchema, types as t } from 'mytosis'

// Initial definition.
const schema = createSchema({
  User: t.Struct.define(function({ string }) {
    this.defineFields({
      name: string,
    })
  }),
  date: t.Primitive.define(function({ string }) {
    return {
      base: string,
      isValid: date => date instanceof Date,
      serialize: date => date.toISOString(),
      deserialize: date => new Date(date),
    }
  }),
})

// Apply some migrations.
schema.migrate({
  User({ date, oneOf }) {
    this.defineFields({
      startDate: oneOf([date, null]),
    })
  },
})

// Create a new instance of a type.
const { User } = schema.types;
const user = User.create({
  startDate: new Date(),
  name: 'Steve',
})
```

## Types
Everything is built on a set of types built into Mytosis. Some are CRDTs, some are just primitives.

```js
// Models a single value
types.Register

// Models key-value pairs
types.Struct

// Defines a custom primitive (derives from a JSON value)
types.Primitive
```

When you define a new type, it produces a type constructor that exposes schema hooks, such as the initial definition, later migrations, and instantiation.
```js
const Definition = types.Register.define(function define({ string }) {})
const type = new Definition(typeName)

{
  getInitialDefinition({ typeName }),
  applyMigration({ graph, migration }),
  getInterface(),
}
```

---

Coming back to these notes after a while, I'm tempted to use a file instead of an API and force the developer to manage types opaquely through a command line app. That would make it harder to accidentally delete migration history, it would be easier to manage cyclic type dependencies, it would remove JavaScript dependence, and the developer wouldn't be forced to read such a hideous API.