
The bare minimum requirement of a **runnable** object is that it can be used in the following way:

```javascript
Promise.resolve(runnable.apply(context)).then(function(finalValue) {
  console.log(finalValue);
});
```

So, the runnable:
* ...MAY BE a function that expects no arguments and a context object for a `this` object, OR an object that defines a custom `.apply()` method.
* ...MAY return a `Promise` which should be allowed to complete before continuing, OR return a straightforward value.

## Settings

### `runnable.isImmediate`
If `true`, then the runnable MUST NOT return a `Promise` object, only a straightforward value.

```javascript
if (runnable.isImmediate) {
  var finalResult = runnable.apply(context);
  console.log(finalResult);
}
```

### `runnable.isContextIndependent`
If `true`, then the runnable MUST ignore its context object, never accessing any properties or methods from it. It is acceptable to pass a `null` context to such a runnable.

### `runnable.isPure`
If `true`, then the runnable MUST NOT cause side-effects at all. `.isContextIndependent` should always be defined as well.

## Context

### `context.spawn()`
Create and return a new child context of the current context.

### `context.parentContext`
The context that spawned this context, or `null` if it is top-level.

### `context.stack`
Array object for stack-based operations to push to and pop from.
