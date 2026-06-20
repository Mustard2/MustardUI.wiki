<img width="274" height="428" alt="Screenshot 2026-01-24 at 13 44 08" src="https://github.com/user-attachments/assets/30d1b176-b850-481d-ba49-9f1a0fe62a9c" />


In this section, you can find the list of **Bone Collections** for the model. Enabling or disabling any of them has **no impact on performance**.

## Tools

Some additional buttons are available:

- **Reset Layer Visibility**  
  Resets the visibility of all bone collections to the state defined by the model creator. This also reverts all "solo" statuses (star buttons).

- **Reset Pose**  
  Resets the pose of the armature to the rest pose defined by the model creator.

- **Transfer Pose/Animation to Active Object**  
  Transfer the action, NLA strips and Armature Object World transform from the selected Armature to the Active Object Armature. This tool removes any action or NLA strips already available on the target Armature. It also works on **posed models** that have no assigned action or NLA strips, transferring the current pose.

## Solo Support

<img width="275" height="429" alt="Screenshot 2026-01-24 at 13 57 46" src="https://github.com/user-attachments/assets/7f2a73da-565f-45a6-b242-6f939f9f00ef" />

When the **"Solo"** buttons are enabled in the UI or the Armature panel, all other Bone Collections are temporarily disabled, consistent with Blender’s behavior.  

> [!NOTE]
> To revert this status, either disable all star buttons or use the **Reset Layer Visibility** operator.
