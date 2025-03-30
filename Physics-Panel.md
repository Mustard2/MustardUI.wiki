<img width="272" alt="Screenshot 2025-03-30 at 23 24 47" src="https://github.com/user-attachments/assets/4a6f0248-8fdc-4fd2-ae49-ee72a73e54ba" />

If the author of the model provides physics support, this panel might be available. Clicking on the button near the name of the Panel, you can easily activate/deactivate all model physics in one click. If more fine-grained control is needed, a list of all the items is available (see next paragraph).

## Physics Items list

A list of the available Physics Items is available. The icon near the item name shows their type.

- **Sphere: Cage**: An item that drives the motion of other Objects through Mesh or Surface Deform modifiers.
- **Collision**: An object with the purpose of active as a collision surface for other objects with Physics.
- **Cartesian axes: Single Item**: An item with Physics modifiers acting only on itself.
- **Bone: Bone Driver**: An item with Physics which drives the motion of bones.

Some buttons are available

<img width="235" alt="Screenshot 2025-03-30 at 23 27 10" src="https://github.com/user-attachments/assets/1707d096-4743-433c-8b59-989eb9837ef7" />

1. Enables this specific item physics.
2. Enables the collisions for this object.
3. Show/hide the current physics object.

Note that the collisions are controlled by the first button, and the second one is unavailable as it would be redundant.

## Settings

Selecting one item in the list enables the possibility to modify the Physics settings. These are standard Blender settings, for more information check the documentation.

## Cache

In this panel you can bake the simulation for the objects in the scene (not only the ones in the UI). Changing the frame values will change the initial/ending frames of the simulation for the objects in the UI, provided the option Unique Frames is not set.
