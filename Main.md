# Overview
Handles all Event Listener on the DOM and displays all messages in Realtime Database API. Also displays user if user is logged in.

## Global variables
- themeModeEl - The element with id themeMode
- searchRecipeFormEl - The element with id searchRecipe
- navigationEl - The element with class off-screen-menu
- hamburgerMenu - The element with class hamburger-menu
- createAccountFormEl - The element with id createAccountForm
- logInFormEl - The element with id logInForm
- logOutBtn - The element with id logOut
- publishMessageFormEl - The element with id publishMessageForm
- popUpModalBtns - All elements with class popUpFormBtn
- closePopUpModalBtns - All elements with class closePopUp
- messageBoardEl - The element with id messageBoard
- messageTextareaEl - The element with id message
- scrollToTopEl - The element with id scrollToTop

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

## Event Listener

### scrollToTopEl.addEventListener('click',scrollToTop)

**Purpose**: Scroll to the top of the page on click.

***

### themeModeEl.addEventListener('change', handleDarkMode.change)

**Purpose**: Switch between light and dark mode on change.

***

### navigationEl.addEventListener('click', event => {})

**Purpose**: Switch between Home, About and Contact tab on click. Also switches to hamburger icon on mobile view.

***

### navigationEl.addEventListener('click', autoHeightOnTextArea)
**Purpose**: Dynamically add height on textarea based on how many lines user add in textarea input.

***

### button.addEventListener('click', event => {})
- A button in a forEach loop on array popUpModalBtns.

**Purpose**: Displays register or log in depending on which user clicks on.

- A button in a forEach loop on array closePopUpModalBtns.

**Purpose**: Removes the closest parent form element of the clicked button.

***

### window.addEventListener('click', event => {})
**Purpose**: Hides the form when everything else except the form is clicked.

***

### hamburgerMenu.addEventListener('click', (event)=>{})
**Purpose**: Displays navigation for mobile view when clicking on hamburger icon.

***

### createAccountFormEl.addEventListener('submit', event => {})
**Purpose**: Post created account to Realtime Database API

***

### logInFormEl.addEventListener('submit', event => {})
**Purpose**: Display logged in user interface and add cookie.

***

### logOutBtn.addEventListener('click', event => {})
**Purpose**: Display guest interface and removes cookie.

***

### publishMessageFormEl.addEventListener('submit', event => {})
**Purpose**: Post a message to Realtime Database API and display it in the DOM.

***

### messageBoardEl.addEventListener('click', event => {})
**Purpose**: Handles all event listeners in all message containers.

**Delete button**: Logged in user can only delete its own messages.

**Like button**: Logged in user can only like a message once. Logged in user can also remove the like.

***