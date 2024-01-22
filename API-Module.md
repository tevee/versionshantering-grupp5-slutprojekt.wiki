# Overview
The API Module handles GET, POST, DELETE and PUT requests with REST API [Realtime Database](https://firebase.google.com/docs/database/rest/start).

# Exported Functions

### async function getUserData(type, key)
**Purpose**: Get object data from Realtime Database via URL. URL contains type and key.

**Parameters**:
 - `type`: The directory where the key lies in.
 - `key` (optional): A generated unique key containing an object.

**Return**: Promise of the fetched object.

**Call example:**

```Javascript
getUserData('users', '-NoDS0Ko_n6UyoWVUYLt')
 .then(data => console.log(data)) // console logs data
 .catch(error => console.log(error)) // console logs error

```

***

### async function postUserData(type, postObj)
**Purpose**: Post object to Realtime Database via URL.

**Parameters**:
 - `type`: The directory where the key lies in.
 - `postObj` : An object with properties.

**Return**: Promise of the fetched object. Contains a generated unique key as a value of the fetched objects property name.

**Call example:**

```Javascript
postUserData('users', {username: 'potato', password: 'salad'})
 .then(data => console.log(data)) // console logs data, data has property name and a generated unique key as value.
 .catch(error => console.log(error)) // console logs error

```

***

### async function deleteUserData(type, key, property)
**Purpose**: Delete object in Realtime Database via URL.

**Parameters**:
 - `type`: The directory where the key lies in.
 - `key`: A generated unique key containing an object.
 - `property` (optional): A property of an object.

**Return**: Promise of the fetched object.

**Call example:**

```Javascript
deleteUserData('users', '-NoDS0Ko_n6UyoWVUYLt', 'username')
 .then(data => console.log(data)) // console logs data
 .catch(error => console.log(error)) // console logs error

```

***

### async function putData(type, putObj, key, prop)
**Purpose**: Override an object in Realtime Database via URL.

**CAUTION**: PUT overrides while PATCH requests updates without overriding, do NOT use PUT request if you wish to update an object without overriding other certain properties.

**Parameters**:
 - `type`: The directory where the key lies in.
 - `putObj`: An object with properties.
 - `key`: A generated unique key containing an object.
 - `prop` (optional): A property of an object.

**Return**: Promise of the fetched object.

**Call example:**

```Javascript
putData('users', {username: 'tomato', password: 'salad'}, '-NoDS0Ko_n6UyoWVUYLt', 'username')
 .then(data => console.log(data)) // console logs data
 .catch(error => console.log(error)) // console logs error

```