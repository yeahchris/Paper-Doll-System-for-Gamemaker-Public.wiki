---

### **.ApplyTemplate()**

| Parameter | Type |
|------------|------|
| _template | string |

Changes the template that the paper doll system is using. The initial template is chosen when the PDS constructor is called.

---

### **.AddSprite()**

| Parameter | Type |
|------------|------|
| _sprite | asset |

Adds a new sprite for the paper doll system to draw on top of all existing sprites.

---

### **.RemoveSprite()**

| Parameter | Type |
|------------|------|
| _sprite | asset |

Removes the first instance of a given sprite and deletes its slot. Use if you're not using static indexes for paper doll layers.

---

### **.ContainsSprite()**

| Parameter | Type |
|------------|------|
| _sprite | asset |

Returns true if the specified sprite is already being drawn by the paper doll system.

---

### **.AddSpriteAtIndex()**

| Parameter | Type |
|------------|------|
| _sprite | asset |
| _index | integer |

Adds a sprite at a specified index for the paper doll system to draw. Sprites at higher indexes will be drawn on top of sprites at lower indexes. Will overwrite an existing sprite at that index if it is already in use. Useful if you want pre-defined equipment "slots."

---

### **.ClearSpriteAtIndex()**

| Parameter | Type |
|------------|------|
| _index | integer |

Clears the sprite at a given index without deleting the slot. Use this if you are using index-based slots for paper doll layers.

---

### **.GetSpriteAtIndex()**

| Parameter | Type |
|------------|------|
| _index | integer |

Returns the sprite at a given index. Returns 0 for an empty slot, undefined if the slot exceeds array length.

---

### **.SetShake()**

| Parameter | Type |
|------------|------|
| _bool | boolean |

Used to toggle the shake effect.

---

### **.GetShake()**

Returns true if the shake effect is currently enabled, false if it is not.

---

### **.SetShakeMagnitude()**

| Parameter | Type |
|------------|------|
| _magnitude | real |

Sets the magnitude of the shake effect that will be used when the SetShake method is active.

---

### **.GetShakeMagnitude()**

Returns the current magnitude of the shake effect.

---


### **.SetAnimation()**

| Parameter | Type |
|------------|------|
| _animation | real |

Takes in an animation number (use an enumerator), retrieves the animation struct, and sets that to be the current animation.

---

### **.GetCurrentAnimation()**

Returns the current animation number.

---

### **.GetAnimationLength()**

| Parameter | Type |
|------------|------|
| _animation | integer |

Returns the array_length of the animation.

---

### **.GetAnimationName()**

| Parameter | Type |
|------------|------|
| _animation | real |

Takes in an animation number (enumerator) and returns the name of that animation as a string.

---

### **.SetPaletteSwap()**

| Parameter | Type |
|------------|------|
| _sprite | asset |
| _palette_sprite | asset |
| _index | integer |

Specifies a palette swap for the given sprite.

---

### **.RemovePaletteSwap()**

| Parameter | Type |
|------------|------|
| _sprite | asset |

Removes the palette swap from the specified sprite.

---

### **.DrawSelf()**

Draws the paper doll system at the calling instance’s X and Y coordinates using default draw parameters (image_xscale, image_yscale, image_blend, image_alpha).

---

### **.DrawSelfExt()**

| Parameter | Type |
|------------|------|
| _x | real |
| _y | real |
| _xscale | real |
| _yscale | real |
| _angle | real |
| _color | constant colour |
| _alpha | real |

Draws the paper doll system, allowing you to pass custom draw values.

---

### **.AnimationEnd()**

Returns true on the frame when the animation completes if the current animation has more than one frame. Otherwise, returns false.

---

### **.Animate()**

Animates the paper doll system. Should be called once per frame to animate.

---

### **.SetCurrentFrame()**

| Parameter | Type |
|------------|------|
| _frame | integer |

Sets the `__currentframe` (similar to `image_index` for the paper doll system, but an integer) to the specified number.

---

### **.GetCurrentFrame()**

Returns the `__currentframe` of the current animation.

---

### **.Cleanup()**

Cleans up the paper doll system. Should be called before deleting the object.