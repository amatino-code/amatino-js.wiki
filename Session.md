_[Documentation](https://github.com/amatino-code/amatino-js/wiki/Entity) > Session_

Sessions are the keys to the Amatino kingdom. All requests to the Amatino API, except those requests to create Sessions themselves, must include two HTTP headers: An integer session identifier, and a Hashed Message Authentication Code (HMAC) signed with a Session API Key.

Creating a Session with a POST request is analogous to 'logging in', and deleting a Session with a DELETE request is analogous to 'logging out'. Your application might wish to create multiple Sessions for a User. For example, one per device.

The formula for the Amatino API HMAC signature is SHA512((Unix timestamp in seconds) + (URI path) + (JSON data)), using the Session API key as the hash key. The HMAC should be URL-safe Base64 encoded. 

## Properties

### `.id` - _Number_

An integer identifier for this Session

_Example_: `4200100`

---
### `.apiKey` - _String_

A URL-safe base-64 encoded 256-bit random number generated in a cryptographically secure manner

_Example_: `"EPcmwPnjFQFWrZjYtM3J6GZMrGA0gC-40cUD0NKK_K0A"`

---
### `.userId` - _Number_

The integer identifier of the User to whom this Session provides credentials

_Example_: `46892412`

## Methods

### static `.createWithEmail()`

#### Parameters

1. email: _String_ - `"clever@cookie.com"`
2. secret: _String_ - `"high entropy passphrase"`
3. callback: (Error, Session)

#### Example

```javascript
const _ = Session.createWithEmail(
  "clever@cookie.com",
  "high entropy passphrase",
  (error, session) => {
    console.log(session.userId) // E.g. logs "46892412"
});
```
---
### static `.createWithUserId()`

_Not Implemented_

---
### `.signature()` -> _String_

Returns a string request HMAC suitable for provision in the `X-Signature` header.

#### Parameters

1. jsonData: _Object_ - `{"some": "request data"}`
2. path: _String_ - `"/transactions"`

#### Example

```javascript
const signature = session.signature(
  {"name": "MegaCorp", "description": "A mega corporation", "region_id": 1},
  "/entities",
);
console.log(signature) // E.g. "yxATCPRKAAXHNiPctNQPHEGGVJF"...
```

---
## `.delete()`

_Not Implemented_
