[Documentation](https://github.com/amatino-code/amatino-js/wiki/Documentation) > Side

Sides are Amatino's name for the fundamental double-entry bookeeping building blocks, the debit and credit. Sides primarily pop up when dealing with [Transactions](https://github.com/amatino-code/amatino-js/wiki/Transaction). Transactions are made up of multiple [Entries](https://github.com/amatino-code/amatino-js/wiki/Entry), each of which must include a Side.

The Side object is an enumeration of two possible values: `.debit` and `.credit`. Each of these values is an `Object` containing a Number `.value` and String `.name`.

### .debit

`.value`: `0`  
`.name`: `"debit"`

### .credit

`.value`: `1`  
`.name`: `"credit"`

## Usage

You will most often use `Side` when creating [Entries](https://github.com/amatino-code/amatino-js/wiki/Entry) as part of [Transactions](https://github.com/amatino-code/amatino-js/wiki/Transaction). See the [Entries documentation](https://github.com/amatino-code/amatino-js/wiki/Entry) for examples of the Side enumeration in action.