# Overview
Handles all Event Listener on the DOM and displays all messages in Realtime Database API. Also displays user if user is logged in.

## Global variables
- themeModeEl: The element with id themeMode
- searchRecipeFormEl: The element with id searchRecipe
- navigationEl: The element with class off-screen-menu
- hamburgerMenu: The element with class hamburger-menu
- createAccountFormEl = The element with id createAccountForm
- logInFormEl = The element with id logInForm
- logOutBtn = The element with id logOut
- publishMessageFormEl = The element with id publishMessageForm
- popUpModalBtns = All element with class popUpFormBtn
- closePopUpModalBtns = All element with class closePopUp
- messageBoardEl = The element with id messageBoard
- messageTextareaEl = The element with id message
- scrollToTopEl = The element with id scrollToTop

***

## Imported functions

### From Module api.js

getUserData, postUserData, deleteUserData, putData

### From Module display.js

displayLoggedInUser, displayGuest, getAndDisplayExistingMessages, displayMessage, displayDeleteBtnForUser

### From Module textarea.js

autoHeightOnTextArea

### From Module navigation.js

handleTabClick

### From Module thememode.js

handleDarkMode

### From Module tonGrupp3.js

scrollToTop, submitSound

***

## 