### Class Name: `line`
A straight path from point A to B

## Example
```lua
local lineLib = require("libraries.GNLineLib")
local my_line = lineLib.new()

my_line
:setA(0,1,0)       -- set the first end
:setB(vec(4,0,0))  -- set the other end in a different way
:setColor(1,0,0,1) -- 4th argument is optional
:setWidth(0.5)     -- sets the width to 0.5 block thick
```

# Properties
|Type|Field|Description| |
|-|-|-|-|
|`Vector3?`|a| First end of the line| |
|`Vector3?`|b| Second end of the line| |
|`Vector4`|color| The color of the line in RGBA| |
|`number`|depth| The offset depth of the line. 0 is normal, 0.5 is farther and -0.5 is closer| |
|`Vector3?`|dir| The difference between the first and second ends position| |
|`integer`|id|...| |
|`number`|length| The distance between the first and second ends| |
|`SpriteTask`|model|...| |
|`number`|width| The width of the line in meters| |
|`boolean`|_queue_update| Whether or not the line should be updated in the next frame|package|
# Methods
|Returns|Methods|
|-|-|
|`line`|line.[new](#linenewpreset)(preset : line?)|
|`line`|line:[setAB](#linesetABx1-y1-z1-x2-y2-z2)(x1 : number, y1 : number, z1 : number, x2 : number, y2 : number, z2 : number)|
||line:[setAB](#linesetABfrom-to)(from : Vector3, to : Vector3)|
|`line`|line:[setA](#linesetAx-y-z)(x : number, y : number, z : number)|
||line:[setA](#linesetApos)(pos : Vector3)|
|`line`|line:[setB](#linesetBx-y-z)(x : number, y : number, z : number)|
||line:[setB](#linesetBpos)(pos : Vector3)|
|`line`|line:[setWidth](#linesetWidthw)(w : number)|
|`line`|line:[setRenderType](#linesetRenderTyperender_type)(render_type : ModelPart.renderType)|
|`line`|line:[setColor](#linesetColorr-g-b-a)(r : number, g : number, b : number, a : number)|
||line:[setColor](#linesetColorstring)(string : string)|
||line:[setColor](#linesetColorrgb)(rgb : Vector4)|
||line:[setColor](#linesetColorrgb)(rgb : Vector3)|
|`line`|line:[setDepth](#linesetDepthz)(z : number)|
|`line`|line:[update](#lineupdate)()|
|`line`|line:[immediateUpdate](#lineimmediateUpdate)()|
## `line.new(preset)`
Creates a new line.  
### Arguments
- `line?` `preset`

### Returns `line`

## `line:setAB(x1, y1, z1, x2, y2, z2)`
Sets both points of the line.  
### Arguments
- `number` `x1`

- `number` `y1`

- `number` `z1`

- `number` `x2`

- `number` `y2`

- `number` `z2`

### Returns `line`

## `line:setAB(from, to)`
Sets both points of the line.  
### Arguments
- `Vector3` `from`

- `Vector3` `to`


## `line:setA(x, y, z)`
Sets the first point of the line.  
### Arguments
- `number` `x`

- `number` `y`

- `number` `z`

### Returns `line`

## `line:setA(pos)`
Sets the first point of the line.  
### Arguments
- `Vector3` `pos`


## `line:setB(x, y, z)`
Sets the second point of the line.  
### Arguments
- `number` `x`

- `number` `y`

- `number` `z`

### Returns `line`

## `line:setB(pos)`
Sets the second point of the line.  
### Arguments
- `Vector3` `pos`


## `line:setWidth(w)`
Sets the width of the line.    
Note: This is in minecraft blocks/meters.  
### Arguments
- `number` `w`

### Returns `line`

## `line:setRenderType(render_type)`
Sets the render type of the line.    
by default this is "CUTOUT_EMISSIVE_SOLID".  
### Arguments
- `ModelPart.renderType` `render_type`

### Returns `line`

## `line:setColor(r, g, b, a)`
Sets the color of the line.  
### Arguments
- `number` `r`

- `number` `g`

- `number` `b`

- `number` `a`

### Returns `line`

## `line:setColor(string)`
Sets the color of the line.  
### Arguments
- `string` `string`


## `line:setColor(rgb)`
Sets the color of the line.  
### Arguments
- `Vector4` `rgb`


## `line:setColor(rgb)`
Sets the color of the line.  
### Arguments
- `Vector3` `rgb`


## `line:setDepth(z)`
Sets the depth of the line.    
Note: this is an offset to the depth of the object. meaning 0 is normal, `0.5` is farther and `-0.5` is closer  
### Arguments
- `number` `z`

### Returns `line`

## `line:update()`
Queues itself to be updated in the next frame.  
### Returns `line`

## `line:immediateUpdate()`
Immediately updates the line without queuing it.  
### Returns `line`

