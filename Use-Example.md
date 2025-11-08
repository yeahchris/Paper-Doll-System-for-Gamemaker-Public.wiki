---
### Game Start
```gml
// Define an animation
enum ANIM {
    WALKRIGHT
}

global.PDSAnimations[ANIM.WALKRIGHT] = new PDSAnimation("Walk Right");
global.PDSAnimations[ANIM.WALKRIGHT].framenumber = [64,65,66,67,68,69];
global.PDSAnimations[ANIM.WALKRIGHT].xscale =      [1,1,1,1,1,1];
global.PDSAnimations[ANIM.WALKRIGHT].duration =    [135,135,135,135,135,135];

PDSVerifyAnimations(global.PDSAnimations);


// Set up a sheet template
// Example shows a sheet template for a sprite sheet with 64x64 pixel frames, 16 frames per row.
AddPDSTemplate("MyTemplate",global.PDSAnimations, 64, 64, 16, true);


```

---
### Object Setup
Assign your object a sprite. The sprite should be the same height/width as a template frame. Use this sprite to set up an appropriate collision mask and sprite origin. Currently the paper doll system will use the values of your assigned sprite's origin when drawing itself.

Example:

<img width="1022" height="590" alt="image" src="https://github.com/user-attachments/assets/d80b713b-3c9f-49b9-a14a-00d322f59e47" />


### Object Create Event
```gml
// Instantiate a paper doll system for this object.
pds = new PaperDollSystem("MyTemplate");

// Add sprites for the paper doll system to draw
pds.AddSprite(spr_body);
pds.AddSprite(spr_pants);
pds.AddSprite(spr_shirt);
pds.AddSprite(spr_hair);

// Set initial animation
pds.SetAnimation(ANIM.WALKRIGHT);
```

---

### Object Draw Event
```gml
pds.DrawSelf();
pds.Animate();
```
### Object Cleanup Event
```gml
pds.Cleanup();
```
