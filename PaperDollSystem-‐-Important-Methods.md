
## .ApplyTemplate() 
**Parameters:**  
- **_template** (string) — The lookup key/name of the template to apply as a single word without spaces.  

Changes the template that the paper doll system is using. Initial template is chosen when the PDS constructor is called.




---


## .AddSprite() 
**Parameters:**  
- **_sprite** (asset) — The sprite asset for the system to add.  

Adds a new sprite for the paper doll system to draw on top of all existing sprites.  

---

## .RemoveSprite()  
**Parameters:**  
- **_sprite** (asset) — The sprite to remove.  

Removes the first instance of a given sprite and deletes its slot. Use if you're not using static indexes for paper doll layers.  

---

## .ContainsSprite()
**Parameters:**  
- **_sprite** (asset) — The sprite to check.  

Returns true if the specified sprite is already being drawn by the paper doll system.  


---

## .AddSpriteAtIndex()  
**Parameters:**  
- **_sprite** (asset) — The sprite to add.  
- **_index** (integer) — The index to add it at.  

Adds a sprite at a specified index for the paper doll system to draw. Sprites at higher indexes will be drawn on top of sprites at lower indexes. Will overwrite an existing sprite at that index if it is already in use. Useful if you want pre-defined equipment "slots."  

---

## .ClearSpriteAtIndex()  
**Parameters:**  
- **_index** (integer) — The index to clear.  

Clears the sprite at a given index without deleting the slot. Use this if you are using index-based slots for paper doll layers.  

---

## .GetSpriteAtIndex()
**Parameters:**  
- **_index** (integer) — The index to check. Returns 0 for an empty slot, undefined if the slot exceeds array length.  

Returns the sprite at a given index.  


---

## .SetShake()
**Parameters:**  
- **_bool** (boolean) — True to enable shake, False to disable it.  

Used to toggle the shake effect.  

---

## .GetShake()  

Returns true if the shake effect is currently enabled, false if it is not.  


---


## .SetShakeMagnitude()
**Parameters:**  
- **_magnitude** (real) — The strength of the shake. Recommended: 1.  

Sets the magnitude of the shake effect that will be used when the SetShake method is active.  





---

## .GetShakeMagnitude()

Returns the current magnitude of the shake effect.  

---


## .GetCurrentAnimation()  

Returns the current animation number.  

---

## .GetAnimationLength()
**Parameters:**  
- **_animation** (integer) — The animation number to check.  

Returns the array_length of the animation.

---

## .GetAnimationName()  
**Parameters:**  
- **_animation** (real) — The animation number (enumerator).  

Takes in an animation number (enumerator) and returns the name of that animation as a string.  


---


## .SetAnimation()
**Parameters:**  
- **_animation** (real) — The animation number.  

Takes in an animation number (use an enumerator), retrieves the animation struct, and sets that to be the current animation.  


---

## .SetPaletteSwap()  
**Parameters:**  
- **_sprite** (asset) — The sprite to apply the palette swap to.  
- **_palette_sprite** (asset) — The palette sprite to use for the swap.  
- **_index** (integer) — The number of pixels into the palette sprite to offset.  

Specifies a palette swap for the given sprite.  



---

## .RemovePaletteSwap()  
**Parameters:**  
- **_sprite** (asset) — The sprite whose palette swap should be removed.  

Removes the palette swap from the specified sprite.  



---

## .DrawSelf()

Draws the paper doll system at the calling instance’s X and Y coordinates using default draw parameters (image_xscale, image_yscale, image_blend, image_alpha).  


---

## .DrawSelfExt()  
**Parameters:**  
- **_x** (real) — X coordinate at which to draw the paper doll system.  
- **_y** (real) — Y coordinate at which to draw the paper doll system.  
- **_xscale** (real) — Horizontal scale multiplier (.5 for half-width, 2 for double-width).  
- **_yscale** (real) — Vertical scale multiplier (.5 for half-height, 2 for double-height).  
- **_angle** (real) — Rotation in degrees.  
- **_color** (constant colour) — The color used to blend with the sprite (c_white for normal).  
- **_alpha** (real) — The alpha transparency, from 0 (invisible) to 1 (opaque).  

Draws the paper doll system, allowing you to pass custom draw values.  



---

## .AnimationEnd() 

Returns true on the frame when the animation completes if the current animation has more than one frame. Otherwise, returns false.  


---

## .Animate()  

Animates the paper doll system. Should be called once per frame to animate.  


---

## .SetCurrentFrame()  
**Parameters:**  
- **_frame** (integer) — The frame number to set as current.  

Sets the __currentframe (equivalent to image_index for the paper doll system) to the specified number.  


---


## .GetCurrentFrame()  

Returns the __currentframe of the current animation.  


---


## .Cleanup()  

Cleans up the paper doll system. Should be called before deleting the object.  






