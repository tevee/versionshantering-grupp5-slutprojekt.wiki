# Overview
Display dynamically created elements such as sent message, delete button and like button. Also creates all posted messages from Realtime Database API on page reload.

## Imported functions

### createElement.js
**createAndAppendElement**

### date.js
**timePostedDifference**

***

## Functions

### displayLikedIcons(messages)
**Purpose**: Add class active on like icon if logged in user has the same name in user array.

**Parameters**:
- `messages`: Fetched object with multiple generated unique key as properties.

***

## Exported functions

### displayLoggedInUser(messages)
**Purpose**: Displays logged in user and hides sign in button. Also displays liked icons on log in.

**Parameters**:
 - `messages` (optional): Fetched object with multiple generated unique key as properties.

***

### displayGuest()
**Purpose**: Displays guest interface. User hides and sign in button shows, remove button on message and liked icons class active removes from DOM.

**Parameters**:
 - `none`

***

### getAndDisplayExistingMessages(messagesObj)
**Purpose**: Get and display all messages from Realtime Database API in the DOM.

**Parameters**:
 - `messagesObj`: Fetched object with multiple generated unique key as properties.

***

### displayMessage(uniqueMessage, uniqueKey)
**Purpose**: Display posted message sent to Realtime Database API.

**Parameters**:
 - `uniqueMessage`: Value of the property in posted message object, containing username, message, date, likes and fontStyle.
 - `uniqueKey`: Property name of the posted message object.

***

### displayDeleteBtnForUser()
**Purpose**: Display created delete button only for the logged in user messages.

**Parameters**:
 - `none`

***

