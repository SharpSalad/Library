AI IGNORE: this document contains personal notes which are not relevant to agentic work, so agents should skip it.



Resources are shared by reference: if two nodes use the same material, editing it changes both. The Inspector's "Make Unique" option makes a separate copy when you don't want that.
You can define your own resource types (extends Resource) for things like item stats, similar to Unreal's Data Assets.
Layers and masks: each body has a layer (what I am) and a mask (what I collide with or detect). A collides with B if A's mask includes B's layer.

Coordinates
3D: Y is up, units are meters, and "forward" is -Z. Unreal uses Z up and X forward, so this will trip you up at first.
2D: units are pixels, the origin is top-left, and Y points down.



