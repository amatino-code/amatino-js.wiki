[Documentation](https://github.com/amatino-code/amatino-js/wiki/Documentation) > Entry

Entries compose [Transactions](https://github.com/amatino-code/amatino-js/wiki/Transaction). An individual Entry allocates some value to an [Account](https://github.com/amatino-code/amatino-js/wiki/Account) as either one of the fundamental [Sides](https://github.com/amatino-code/amatino-js/wiki/Side): a debit or a credit. All together, those debits and credits will add up to zero, satisfying the fundamental double-entry accounting equality.

When utilising the Amatino API, operations involving Entries always occur as part of a Transaction request. For example, when creating a Transaction, you will specify a JSON Array of Entry objects under the entries key. You will never send or recieve an Entry object on its own to or from the Amatino API.

## Properties

### `.side` - [_Side_](https://github.com/amatino-code/amatino-js/wiki/Side)

The fundamental side of this Entry, a debit or a credit.

_Example_: [Side](https://github.com/amatino-code/amatino-js/wiki/Side).debit

---
### `.description` - _String_

A friendly description of this Entry. Suitable for a more granular description than that provided to the containing Transaction. You might also provide an empty string if the containing Transaction's description already provides sufficient information.

_Example_: `"Portion of transaction allocating prior customer deposit to revenue"`

---
### `.accountId` - _Number_

The integer identifier of the [Account](https://github.com/amatino-code/amatino-js/wiki/Account) to which this Entry allocates value.

_Example_: `42`

---
### `.amount` - _String_

A string describing the amount of value this Entry allocates.

_Example_: `"100.42"`

## Constructor

You will use the `constructor` to initialise Entries for inclusion in [Transactions](https://github.com/amatino-code/amatino-js/wiki/Transaction). For example, see the `constructor` in action in the [`Transaction.createWithGlobalUnit()`](https://github.com/amatino-code/amatino-js/wiki/Transaction#static-createwithglobalunit) static method.

### Parameters

1. `side`: [_Side_](https://github.com/amatino-code/amatino-js/wiki/Side)
2. `description`: _String_
3. `account`: [_Account_](https://github.com/amatino-code/amatino-js/wiki/Account)
4. `amount`: _String_

### Example

```javascript
const debitEntry = new Entry(
  Side.debit,
  "Increase value of cash on hand",
  cashOnHand, // an instance of type Account,
  amount: "42.42"
)
```

