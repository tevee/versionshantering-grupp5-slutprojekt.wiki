# Overview
The API Module handles GET, POST, DELETE requests with REST API [Realtime Database](https://firebase.google.com/docs/database/rest/start).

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
.then(data => //do something with data)
.catch(error => //do something with error)

```

***