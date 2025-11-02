

---

# 🧠 PaperDollSystem Methods

---

## Static Function : ApplyTemplate  
**Parameters:**  
- **_template** (string) — The name of the template to apply as a single word without spaces.  

Applies a previously created template to the paper doll system.  




---

## Static Function : GetFrame  
**Parameters:**  
- **_framenum** (integer) — The frame number.  

Takes in a frame number (counted left to right, top to bottom) and returns the X and Y coordinates (in frames) for that frame.  





---

## Static Function : AddSprite  
**Parameters:**  
- **_sprite** (asset) — The sprite asset for the system to add.  

Adds a new sprite for the paper doll system to draw on top of all existing sprites.  



---

## Static Function : AddSpriteAtIndex  
**Parameters:**  
- **_sprite** (asset) — The sprite to add.  
- **_index** (integer) — The index to add it at.  

Adds a sprite at a specified index for the paper doll system to draw. Sprites at higher indexes will be drawn on top of sprites at lower indexes. Will overwrite an existing sprite at that index if it is already in use. Useful if you want pre-defined equipment "slots."  


---

## Static Function : SetShakeMagnitude  
**Parameters:**  
- **_magnitude** (real) — The strength of the shake. Recommended: 1.  

Sets the magnitude of the shake effect that will be used when the SetShake method is active.  





---

## Static Function : GetShakeMagnitude  

Returns the current magnitude of the shake effect.  


---

## Static Function : SetShake  
**Parameters:**  
- **_bool** (boolean) — True to enable shake, False to disable it.  

Used to toggle the shake effect.  



---

## Static Function : GetShake  

Returns true if the shake effect is currently enabled, false if it is not.  


---

## Static Function : ClearSpriteAtIndex  
**Parameters:**  
- **_index** (integer) — The index to clear.  

Clears the sprite at a given index without deleting the slot. Use this if you are using index-based slots for paper doll layers.  



---

## Static Function : RemoveSprite  
**Parameters:**  
- **_sprite** (asset) — The sprite to remove.  

Removes the first instance of a given sprite and deletes its slot. Use if you're not using static indexes for paper doll layers.  


---

## Static Function : GetAnimationName  
**Parameters:**  
- **_animation** (real) — The animation number (enumerator).  

Takes in an animation number (enumerator) and returns the name of that animation as a string.  


---

## Static Function : ContainsSprite  
**Parameters:**  
- **_sprite** (asset) — The sprite to check.  

Returns true if the specified sprite is already being drawn by the paper doll system.  


---

## Static Function : GetSpriteAtIndex  
**Parameters:**  
- **_index** (integer) — The index to check. Returns 0 for an empty slot, undefined if the slot exceeds array length.  

Returns the sprite at a given index.  


---

## Static Function : SetAnimation  
**Parameters:**  
- **_animation** (real) — The animation number.  

Takes in an animation number (enumerator), retrieves the animation struct, and sets that to be the current animation.  


---

## Static Function : SetPaletteSwap  
**Parameters:**  
- **_sprite** (asset) — The sprite to apply the palette swap to.  
- **_palette_sprite** (asset) — The palette sprite to use for the swap.  
- **_index** (integer) — The number of pixels into the palette sprite to offset.  

Specifies a palette swap for the given sprite.  



---

## Static Function : RemovePaletteSwap  
**Parameters:**  
- **_sprite** (asset) — The sprite whose palette swap should be removed.  

Removes the palette swap from the specified sprite.  



---

## Static Function : DrawSelf  

Draws the paper doll system at the calling instance’s X and Y coordinates using default draw parameters (image_xscale, image_yscale, image_blend, image_alpha).  


---

## Static Function : DrawSelfExt  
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

## Static Function : AnimationEnd  

Returns true on the frame when the animation completes if the current animation has more than one frame. Otherwise, returns false.  


---

## Static Function : GetCurrentFrame  

Returns the current frame of the current animation as an integer.  


---

## Static Function : Animate  

Animates the paper doll system. Should be called once per frame to animate.  


---

## Static Function : SetCurrentFrame  
**Parameters:**  
- **_frame** (real) — The frame number to set as current.  

Sets the current frame of the current animation to the specified frame.  


---

## Static Function : MillisecondstoGameFrames  
**Parameters:**  
- **_milliseconds** (real) — The duration in milliseconds to convert.  

Converts milliseconds to game frames. Used internally by the paper doll system when using templates that time animations in milliseconds. Typically does not need to be called manually.



---

## Static Function : GetCurrentAnimation  

Returns the current animation number.  


---

## Static Function : GetAnimationStruct  
**Parameters:**  
_animation  

Returns the current animation’s struct.

**Parameter Details:**  
- **_animation** (real) — The animation number.  


---

## Static Function : FrameCoordsToPixelCoords  
**Parameters:**  
- **_x** (integer) — The frame’s X coordinate, usually returned by GetFrame.  
- **_y** (integer) — The frame’s Y coordinate, usually returned by GetFrame.  

Takes in the frame X/Y coordinates for a given sheet frame and returns the pixel coordinates for that frame. Typically used internally by PDS drawing methods.  Typically does not need to be called manually.




---

## Static Function : Cleanup  

Cleans up the paper doll system. Should be called before deleting the object.  






