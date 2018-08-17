[Documentation](https://github.com/amatino-code/amatino-js/wiki/Documentation) > Transaction

A Transaction is an exchange of value between two or more [Accounts](https://github.com/amatino-code/amatino-js/wiki/Account). For example, the raising of an invoice, the incrurring of a liability, or the receipt of a payment. Many Transactions together, each touching the same Account, form an Account Ledger, and the cumulative sum of the Transactions form an Account Balance.

Transactions are composed of [Entries](https://github.com/amatino-code/amatino-js/wiki/Entry), each of which includes a debit or credit (The fundamental [Sides](https://github.com/amatino-code/amatino-js/wiki/Side)). The sum of all debits and credits in all the Entries that compose a Transaction must always equal zero.

Transactions may be retrieved and created in arbitrary units, either a Global Units or Custom Units. Amatino will transparently handle all unit conversions. For example, a Transaction could be created in Australian Dollars, touch an Account denominated in Pounds Sterling, and be retrieved in Bitcoin.

## Properties

### `.id` - _Number_

An identifier for this Transaction, unique within an Entity[https://github.com/amatino-code/amatino-js/wiki/Entity]

_Example_: `5982`

---
### `.session` - [_Session_](https://github.com/amatino-code/amatino-js/wiki/Session)

The [Session](https://github.com/amatino-code/amatino-js/wiki/Session) used to initialise this Transaction.

---
### `.entity` - [_Entity_](https://github.com/amatino-code/amatino-js/wiki/Entity)

The [Entity](https://github.com/amatino-code/amatino-js/wiki/Entity) of which this Transaction is a member

---
### `.transactionTime` - [_Date_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)

The time at which this Transaction is effected

_Example_: `2018-07-15T07:55:12.178Z`

---
### `.versionTime` - [_Date_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)

The time at which this Transaction version was created

_Example_: `2018-08-16T07:55:13.200Z`

---
### `.version` - _Number_

The integer sequential version of this Transaction. For example, if this Transaction had been edited four times, it would be version 4.

_Example_: `4`

---
### `.authorId` - _String_

A String holding an integer identifier of the User who authored this Transaction version. Because User ID's are 64-bit integers, outside the range of the JavaScript Number type, Amatino JS holds the ID in a String.

_Example_: `"16071022904497917"`

---
### `.active` - _Boolean_

Indicates whether this Transaction is active (`true`) or deleted (`false`).

_Example_: `true`

---
### `.description` - _String_

A friendly description of this Transaction.

_Example_: `"Move some cash into my super-secret Cayman Islands account"`

---
### `.globalUnitId` - _Number_ or _`Null`_

The integer identifier of the Global Unit denomination in which this Transaction is being viewed, if it is being viewed in a Global Unit. Otherwise `null`.

_Example_: `5`

---
### `.customUnitId` - _Number_ or _`Null`_

The integer identifier of the Custom Unit denomination in which this Transaction is being viewed, if it is being viewed in a Custom Unit. Otherwise `null`.

_Example_: `null`

---
### `.entries` - [_`[Entry]`_](https://github.com/amatino-code/amatino-js/wiki/Entry)

An Array of [Entry](https://github.com/amatino-code/amatino-js/wiki/Entry) instances, providing the debits & credits that compose this Transaction.

## Methods

### static `.retrieve()`

Retrieve an existing Transaction by its identifier.

#### Parameters

1. session: [_Session_](https://github.com/amatino-code/amatino-js/wiki/Session)
2. entity: [_Entity_](https://github.com/amatino-code/amatino-js/wiki/Entity)
3. transactionId: _Number_
4. callback: (Error, Transaction)

#### Example

```javascript
const _ = Transaction.retrieve(
  session, // An instance of a Session
  megaCorp, // The Entity that contains the target Transaction
  42,
  (error, transaction) => {
    // Woot, Transaction instance retrieved!
  }
)
```

---
### static `.createWithGlobalUnit()`

Create a new Transaction denominated in a Global Unit, e.g. U.S. Dollars

#### Parameters

1. session: [_Session_](https://github.com/amatino-code/amatino-js/wiki/Session)
2. entity: [_Entity_](https://github.com/amatino-code/amatino-js/wiki/Entity)
3. transactionTime: [_Date_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)
4. description: _String_
5. globalUnitId: _Number_
6. entries: [[_Entry_]](https://github.com/amatino-code/amatino-js/wiki/Entry)
7. callback: (Error, Transaction)

#### Example

```javascript
const _ = Transaction.createWithGlobalUnit(
  session,
  megaCorp,
  Date(),
  "Recognise sale of excellent good and/or service",
  5, // happens to be the Global Unit ID of U.S. Dollars
  [
    new Entry(Side.debit, '', customerDeposits, "42"),
    new Entry(Side.debit), '', cash, "378"),
    new Entry(Side.credit, '', subscriptionRevenue, "420")
  ],
  (error, transaction) => {
    console.log(transaction.description);
  }
)
```

---
### static `.createWithCustomUnit()`

Create a new Transaction denominated in a Custom Unit, e.g. a crypto-asset, stock, or currency not provided in Global Unit form.

#### Parameters

1. session: [_Session_](https://github.com/amatino-code/amatino-js/wiki/Session)
2. entity: [_Entity_](https://github.com/amatino-code/amatino-js/wiki/Entity)
3. transactionTime: [_Date_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)
4. description: _String_
5. customUnitId: _Number_
6. entries: [[_Entry_]](https://github.com/amatino-code/amatino-js/wiki/Entry)
7. callback: (Error, Transaction)


#### Example

```javascript
const _ = Transaction.createWithCustomUnit(
  session,
  megaCorp,
  Date(),
  "Speculate on some crypto",
  19, // ID of a Custom Unit you have created, maybe a Bitcoin
  [
    new Entry(Side.debit, '', coinbaseAccount, "0.00412"),
    new Entry(Side.credit, '', bankAccount, "0.00412")
  ],
  (error, transaction) => {
    console.log(transaction.description);
  }
)
```

---
### `.update()`

Modify the properties of an existing Transaction

#### Parameters

1. transactionTime: [_Date_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)
2. description: _String_
3. globalUnitId: _Number_ or `null`
4. customUnitId: _Number_ or `null`
5. entries: [[_Entry_]](https://github.com/amatino-code/amatino-js/wiki/Entry)
6. callback (Error, Transaction)

#### Example

```javascript
transaction.update(
  transaction.transactionTime,
  "Fancy new Transaction description",
  transaction.globalUnitId,
  transaction.customUnitId,
  transaction.entries,
  (error, updatedTransaction) => {
    console.log(updatedTransaction.description);
  }
);
```

---
### `.delete()`

Delete a Transaction. In practice, the Transaction's `active` parameter is set to `false`, and it may be recovered later if desired, using `.restore()`.

#### Parameters

1. callback(Error, Transaction)

#### Example

```javascript
transaction.delete((error, deletedTransaction) -> {
  console.log(deletedTransaction.active); // logs `false`
});
```

---
### `.restore()`

_Not implemented_