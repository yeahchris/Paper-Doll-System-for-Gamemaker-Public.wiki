### **.GetFrame()**

| Parameter | Type |
|------------|------|
| _framenum | integer |

Takes in a frame number (counted left to right, top to bottom) and returns the X and Y coordinates (in frames) for that frame. Typically does not need to be called manually.

---

### **.FrameCoordsToPixelCoords()**

| Parameter | Type |
|------------|------|
| _x | integer |
| _y | integer |

Takes in the frame X/Y coordinates for a given sheet frame and returns the pixel coordinates for that frame. Typically used internally by PDS drawing methods. Typically does not need to be called manually.

---

### **.GetAnimationStruct()**

| Parameter | Type |
|------------|------|
| _animation | real |

Returns the specified animation’s struct. Doesn't typically need to be called, but potentially useful if you want to, say, edit an animation during runtime.

---

### **.MillisecondstoGameFrames()**

| Parameter | Type |
|------------|------|
| _milliseconds | real |

Converts milliseconds to game frames. Used internally by the paper doll system when using templates that time animations in milliseconds. Typically does not need to be called manually.
