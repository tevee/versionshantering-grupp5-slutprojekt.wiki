# Overview
The Navigation module handles the tabs feature.

## Exported Functions


### handleTabClick()

**Purpose**: Handle the click event on a tab button. If the clicked target is a button and not currenty active, it sets the active tab group.

**Parameters**: 
- `{ target }`: The target of the event object.

***

### unsetActiveTabGroup()

**Purpose**: Unsets the active state from the currently active tab group.

***

### setActiveTabGroup(id)

**Purpose**: Sets the active state for the specified tab group by its `id`.

**Parameters**:
- `id` (required): The id of the tab group to be made active (e.g., "home").

***

### getActiveLink()

**Returns**: DOM of currently active nav link.

***

### getActiveTab()

**Returns**: DOM of currently active tab panel.