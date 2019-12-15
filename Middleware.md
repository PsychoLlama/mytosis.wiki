Every read and write in Mytosis should generate a context object. That object is "dispatched" in order to perform an effect. Every dispatch goes through a middleware function.

Interceptors are designed for the following use cases:
- Storage adapter write batching.
- Real-time updates for database visualization tools.
- At-rest encryption (also possible in a storage adapter).
- Debugging tools.
- Preventing certain updates from hitting disk (in-memory only).
- Keeping logs of local changes.

```js
const db = database({
  middleware: next => async update => {
    const startTime = Date.now()
    await next(update)
    console.log('Update took:', Date.now() - startTime, 'milliseconds')
  },
})
```

Prior art:
- [Redux middleware](https://redux.js.org/advanced/middleware)
- [Koa middleware](https://koajs.com/#cascading)