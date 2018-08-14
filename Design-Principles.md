These are the principles that Amatino code attempts to adhere to. They are applicable to Amatino JS, as well as Amatino client libraries in other languages. These principles are not hard and fast rules, and are absolutely open to debate.

1. [Object oriented](https://github.com/amatino-code/amatino-js/wiki/Design-Principles#1-object-oriented)
2. [Pervasive immutability](https://github.com/amatino-code/amatino-js/wiki/Design-Principles#2-pervasive-immutability)
3. [No third party dependencies](https://github.com/amatino-code/amatino-js/wiki/Design-Principles#3-no-third-party-dependencies)

## 1. Object Oriented

The Amatino API is modelled as a set of objects, and the actions that may be taken with respect to those objects. For example, the [Account](https://amatino.io/documentation/accounts) object may be created, updated, deleted, and so forth.

Amatino JS follows the same model, mirroring each API object with an ECMAScript 2015 style `class`. Actions that do not require an existing instance of an object are declared `static`, others are instance methods.

```javascript
class Account {
   static create() {}
   static retrieve() {}
   update() {}
   delete() {}
}
```

Each method should return `null`, and call a supplied callback upon asynchronous request completion. Callbacks should always take an optional error, followed by an optional instance of the object.

Generally, `constructor` is not intended to be used publicly and is not documented. Rather, it serves private class methods that initialise instances for provision to callbacks.

```javascript
function callback(error, account) {
  // Handle errors, or utilise the returned Account instance
}
```

In future, it may be appropriate for all asynchronous methods to return `Promises`, or for there to be a `Promise` returning version of each method.

## 2. Pervasive Immutability

Mutable objects require a developer to reason about state. Any local change made to an Amatino object is only theoretical, given that concrete change must be made via the HTTP API. Thus the cognitive load required for reasoning about state is further increased. Immutability is preferred.

Every object in the Amatino JS library should be immutable. Obviously, true immutability is impossible in JavaScript in 2018. However, the objective is not to _stop_ a developer from mutating objects, any more than we might try to stop a developer re-compiling the Swift library with `let` properties converted to `var`.

Rather, the objective is to strongly hint to the developer that the library behaves in a certain way, and that some operations would, if effected, yield undefined or undesirable behaviour.

In practice this means that each object class should define explicit `get` and `set` methods. The former retrieves a value from an internal, private* variable, and the latter throws an `Error` should a developer accidentally attempt to set a value.

```javascript
class Account {
  get name() { return this._name };
  set name(x) { throw Error('Account instances are immutable. Use .update() to modify') }
}

// Later on that day...

console.log('Asset account name: ' + account.name);
account.name = 'New name'; // throws Error
```

`*` Private in the sense that the variable name, say prefixed with an underscore, hints to the developer that it is not intended for public usage, and is not publicly documented.

Why not use `Object.freeze()`? `.freeze()` would definitely result in less verbose class definitions. However, there are two problems with `.freeze()` that lead me to lean away:

1. All static methods initialising object instances must remember to insert `.freeze()` into their execution. This feels like a Do-Not-Repeat-Yourself / Single-Source-Of-Truth violation, and could lead to accidental initialisation of mutable instances.
2. Attempts to set a property on a frozen object fail silently, whereas the set/get design throws an explicit error. Thus set/get trades definition verbosity for friendlier failure for the developer. Remember, the objective is not _stop_ a developer mutating an instance, the objective is to alert the developer to the fact that such mutation would cause undefined / undesired behaviour. A silent failure is hardly an alert!

## 3. No Third Party Dependencies

Amatino JS should not require the installation of third party dependencies, for the following reasons.

### a. Extra decision load

Amatino is itself a third-party dependency for whatever project might choose to integrate it. Including third-party dependencies within Amatino creates extra decision load for a developer as they consider including Amatino.

### b. Integration complexity

NPM is generally great at managing dependency hell, but it is not perfect. Failures can and do occur, especially for less-experienced developers or developers whose interest in NPM / Node.js is tangential rather than core to their project.

### c. No compelling need

Amatino JS is, when boiled down, a mere wrapper around HTTP requests. It is not doing anything particularly complex or algorithmically demanding. While third party dependencies may abstract away some simple tasks, the tradeoff is not worth it.