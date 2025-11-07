Welcome! This page will have a brief overview of the overall design of the system.

---
**You're probably looking for the actual documentation. If so, look over here**
**------------------------------------------------------------------------------------------------------------------------------------->**

---

My paper doll system is a prototype struct/method based paper doll animation system made for Gamemaker.

There are three main components to the paper doll system:

- **Templates**, created via the AddPDSTemplate() function are structs which live in a global struct. Templates tell the paper doll system about the physical characteristics of its sprite sheets; the height/width of each frame, and the number of frames in a row, and the array of animations it should use.

- **Animations**, which are structs of arrays created via the PDSAnimation() constructor. Animations should go in a (typically global) array of animations.
Animations can all go into the same array, or you can separate animations out by template. Animation structs tell the paper doll system which frames to use for a given animation, whether each frame should be drawn normally or mirrored, and how long to show each frame for.

- **Paper Doll Systems**, which are structs that get instantiated via the PaperDollSystem() constructor and live on game objects (or in globals, if you like?). The paper doll system is the brains of the operation, and has a variety of static methods for giving commands to the paper doll system and getting information from the paper doll system.

To set the system up you must first:


- Define one or more animations within an array using the PDSAnimation() constructor, and adding frame/xscale/frame duration information for each.
- Define a sheet template by calling the AddPDSTemplate() function, assigning it an animation array to use.
- Create a paper doll system by calling the PaperDollSystem() constructor, and assign it the template.
- Use the methods on the PaperDollSystem constructor to send commands to the paper doll system, including: adding/removing sprites, getting or setting the current animation, checking details about the current animation to advise the logic of your game object or state machine, etc.

Read the individual function and method descriptions for more info, and check out the setup example here on the wiki.

