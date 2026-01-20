# Quick UI Setup

MustardUI provides several options to quickly set up a working UI for your models.

## Smart Check

<img width="385" alt="Screenshot 2025-03-30 at 22 10 02" src="https://github.com/user-attachments/assets/029fb9ff-fa97-416c-9296-338db26ccaf1" />

The **Smart Check** function automatically evaluates the scene and applies recommended settings to make the UI functional.

Depending on the options requested:

- **Outfits Collections**: If [MustardUI Naming Convention](#mustardui-naming-convention) is enabled, outfit collections are automatically added to the panel.
- **Bone Collections**: If the armature is **MHX** or **Rigify**, bone collections are added to the Armature panel.
- **Global Modifiers**: Detects available modifiers on Body, Outfits, or Hair and adds the corresponding global settings. For example, if the Body has a **Triangulate** modifier, it will appear as a global setting for the Body.
- **Body Custom Properties**: Adds properties with names starting with `MustardUI Bool -` or `MustardUI Float -`.  
  > Note: This works only for Body Custom Properties, not for Outfits or Hair.

Some additional minor checks and automatic additions are also performed. All imported settings can be modified later in the **Configuration** menu.

> **Warning**  
> Most Smart Check operations will **override existing settings**. Only use this button if you are okay with losing manually configured options.

The same **Smart Check** button is also available in other sections of the **Configuration** panel. Those buttons only check settings for the associated panel.

## MustardUI Naming Convention

See the [previous chapter](#mustardui-naming-convention) for detailed information.
