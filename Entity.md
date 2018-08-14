_[Documentation](https://github.com/amatino-code/amatino-js/wiki/Documentation) > Entity_

An Amatino entity is a economic unit to be described by accounting information. Entities are described by [Accounts](https://amatino.io/documentation/accounts) and Transactions.

Examples of an Entity include a legal company, a consolidated group of companies, a project, or even a person.

Users may be granted fine-grained permissions to read and or write to individual Accounts within an Entity.

## Properties

### `.session` - [_Session_](https://github.com/amatino-code/amatino-js/wiki/Session)

The [Session](https://github.com/amatino-code/amatino-js/wiki/Session) used to retrieve or create this Entity.

_Example_: See [Session](https://github.com/amatino-code/amatino-js/wiki/Session) object

---
### `.id` - _String_

A unique Amatino identifier for this Entity

_Example_: `"oB3cjSNKXklkJ4Tb"`

---
### `.name` - _String_

The friendly name of this Entity

_Example_: `"MegaCorp"`

---
### `.ownerId` - _Number_

A unique identifier of the Amatino User who owns this Entity

_Example_: `689323`

---
### `.permissionsGraph` - _Object_
A description of the permissions granted to Amatino Users with respect to this Entity.

_Example_: `{'9523413': {'56': {'write': False, 'read': True}}, '5235891': {'56': {'write': True, 'read': True}, '725': {'write': False, 'read': True}}}`

_Note_: Expect the permissions graph to be refactored as an expressive object in future, with methods such as `.grantsReadTo(user)`

---
### `.description` - _String_

Friendly description of this Entity

_Example_: `"A company devoted to complete and utter world domination"`

---
### `.regionId` - _Number_

The integer identification of the Region in which this Entity is physically stored

_Example_: `4`

---
### `.active` - _Boolean_

A flag indicating whether this Entity is active, or is deleted

_Example_: `true`

## Methods

### static `.create()`

#### Parameters

1. session: _Session_
2. name: _String_ - `"My First Entity"`
3. description: _String_ - `"Cayman Islands holding company"`
4. storageRegionId: [Optional]_Number_ - `4` or `null`
5. callback: (Error, Entity)

#### Example

```javascript
const _ = Entity.create(
  session,
  "My First Entity",
  "Cayman Islands holding company",
  null,
  (error, entity) => {
    console.log(entity.name) // Logs "My First Entity"
});
```
---
### static `.retrieve()`

#### Parameters

1. session: _Session_
2. entityId: _String_
3. callback: (Error, Entity)

#### Example

```javascript
const _ = Entity.retrieve(
  session,
  "oB3cjSNKXklkJ4Tb",
  (error, entity) => {
    console.log(entity.id) // Logs "oB3cjSNKXklkJ4Tb"
});
```
---
### `.update()`

_Not implemented_

---
### `.delete()`

_Not implemented_