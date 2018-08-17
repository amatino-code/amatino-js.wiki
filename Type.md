_[Documentation](https://github.com/amatino-code/amatino-js/wiki/Documentation) > Type_

Double-entry accounting divides accounts into five fundamental types: Assets, liabilities, equities, incomes and expenses. Throughout Amatino, these five constants are referred to as Types.

You will most often encounter Types when creating [Accounts](https://github.com/amatino-code/amatino-js/wiki/Account). Erstwhile, most of the work that Types do occurs behind the scenes, and you won't need to interact with them directly.

Under the hood, Types allow Amatino to maintain the fundamental double-entry equality, wherein all accounts balance to zero.

The Type object is an enumeration of the five possible types: `.asset`, `.liability`, `equity`, `income`, and `expense`. Each value is itself an `Object` containing a Number `.value` and String `.name`.

### `.asset`

`.value`: `1`  
`.name`: `"asset"`

### `.liability`

`.value`: `2`  
`.name`: `"liability"`

### `.equity`

`.value`: `3`  
`.name`: `"equity"`

### `.income`

`.value`: `4`  
`.name`: `"income"`

### `.expense`

`.value`: `5`  
`.name`: `"expense"`

## Usage

You will most often need to use the Type enumeration when creating or updating [Accounts](https://github.com/amatino-code/amatino-js/wiki/Account). In such cases, you will pass a Type value as a parameter. For example, you might pass `Type.asset` when creating an asset Account. Account objects provide their Type in their `.type` property.

See the [Account class documentation](https://github.com/amatino-code/amatino-js/wiki/Account) for examples of Type in action.




