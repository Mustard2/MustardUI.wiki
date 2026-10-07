<img width="377" alt="" src="https://raw.githubusercontent.com/wiki/Mustard2/MustardUI/images/model-toolkit-armature.png" />

Armature tools for creators are available.

## IK Spline tool

Add an IK Spline tool to a chain of bones (not necessarily connected). Select the bones in Pose Mode, the last one being the tip of the chain (at least 4 bones).

- **Controllers** and **Resolution** — number of controllers of the spline, and subdivisions of each segment of the curve.
- **Bendy Bones** — convert the bones of the chain to bendy bones, with the given number of **Segments**.

The **X** button removes the IK Spline from the chain of the selected bone, optionally deleting the controller bones and resetting the bendy bones.

![Image](https://github.com/user-attachments/assets/038412e4-7f3a-4e7c-90ac-83c005ddbe34)

## Face Controller

Adds a Face Controller rig to the model, parented to the **Head Bone**. Enable **Add Collection to Armature Panel** to show its bone collection in the [Armature](Creator-Armature) panel.

The tool is disabled if another face controller is already available on the model. The **X** button removes the Face Controller.
