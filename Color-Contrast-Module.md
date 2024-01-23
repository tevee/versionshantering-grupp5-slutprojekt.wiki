# Overview
Set a contrast on text color based on the received background color

## Functions

### hexToRgb(hexColor)
**Purpose**: Convert hex color to rgb.

**Parameters**:
- `hexColor`: A hex color.

**Return**: Rgb value of the hex color or null.

***

## Exported functions

### setContrast(hexColor)
**Purpose**: Get either a darker or brighter text color based on the brightness of the converted rgb color.

**Parameters**:
 - `hexColor`: A hex color.

**Return**: A darker or brighter text color in hex color.
