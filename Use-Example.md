---
### Game Start

// Define an animation
enum ANIM {
    WALKRIGHT
}

global.PDSAnimations[ANIM.WALKRIGHT] = new PDSAnimation("Walk Right");
global.PDSAnimations[ANIM.WALKRIGHT].framenumber = [64,65,66,67,68,69];
global.PDSAnimations[ANIM.WALKRIGHT].xscale =      [1,1,1,1,1,1];
global.PDSAnimations[ANIM.WALKRIGHT].duration =    [135,135,135,135,135,135];

PDSVerifyAnimations(global.PDSAnimations);

```gml
// Set up a sheet template
AddPDSTemplate("MyTemplate",global.PDSAnimations, 64, 64, 16, true);


```

---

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
