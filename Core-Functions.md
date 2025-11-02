# Core Functions

---

## AddPDSTemplate()

**Parameters:**  
- **_key** (string) — A one-word key for storing/retrieving the template. Will be used as a key to identify and retrieve the template. No spaces.  
- **_animation_array** (array) — The array of animations to assign to this template.  
- **_frame_width** (integer) — The width (in pixels) of an individual frame on the sprite sheets for this template.  
- **_frame_height** (integer) — The height (in pixels) of an individual frame on the sprite sheets for this template.  
- **_sheet_width** (integer) — The width (in frames) for a given row on the sprite sheet.  
- **_uses_milliseconds** (boolean) — Controls whether the paper doll system will use milliseconds or game frames for a frame's duration when reading an animation struct. True/False.  

Adds a new sheet template that you can use for a paper doll system. Applied to a paper doll system when you create one. Can also be changed later by calling the ApplyTemplate method.




---

## PaperDollSystem() constructor

Returns a new Paper Doll System. The paper doll system has a variety of static methods for issuing commands to the paper doll system. See individual methods' descriptions for details.  

**Parameters:**  
- **_template_key** (string) — The sheet template for the Paper Doll System to use.  


---


## PDSAnimation() constructor

**Parameters:**  
- **_name** (string)  The name of the animation as a string.

Returns an empty animation struct. Used for building animations. Animation structs contain the following variables the following variables:  
- **framenum** (array) — an array of numbered frames for the animation.  
- **xscale** (array) — an array of xscales for the corresponding frame (1 to draw it normally, -1 to mirror it).  
- **duration** (array) — an array of numbers indicating the amount of time to show that frame for. Duration can be set either in frames or milliseconds (determined by the sheet template assigned to the paper doll system).  


---

## PDSVerifyAnimations()

**Parameters:**  
- **_array**  The array of animations to check.

Checks for data entry errors in animation arrays.  




