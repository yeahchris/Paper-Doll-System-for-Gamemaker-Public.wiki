
---

# 🧠 PaperDollSystem Static Methods

---



## .GetFrame()
**Parameters:**  
- **_framenum** (integer) — The frame number.  

Takes in a frame number (counted left to right, top to bottom) and returns the X and Y coordinates (in frames) for that frame.  Typically does not need to be called manually.


---



## .FrameCoordsToPixelCoords()  
**Parameters:**  
- **_x** (integer) — The frame’s X coordinate, usually returned by GetFrame.  
- **_y** (integer) — The frame’s Y coordinate, usually returned by GetFrame.  

Takes in the frame X/Y coordinates for a given sheet frame and returns the pixel coordinates for that frame. Typically used internally by PDS drawing methods.  Typically does not need to be called manually.




---



## .GetAnimationStruct()  
**Parameters:**  
_animation  

Returns the current animation’s struct.

**Parameter Details:**  
- **_animation** (real) — The animation number.  


---

## .MillisecondstoGameFrames()  
**Parameters:**  
- **_milliseconds** (real) — The duration in milliseconds to convert.  

Converts milliseconds to game frames. Used internally by the paper doll system when using templates that time animations in milliseconds. Typically does not need to be called manually.



---