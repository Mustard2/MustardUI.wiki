MustardUI provides several options to quickly set a working UI.

## Smart Check

<img width="385" alt="Screenshot 2025-03-30 at 22 10 02" src="https://github.com/user-attachments/assets/029fb9ff-fa97-416c-9296-338db26ccaf1" />

This function tries to automatically find some settings evaluating the scene.

Depending on the options requested:
- if [MustardUI Naming Convention](MustardUI-Naming-Convention) is enabled, the Outfits collections are added to the panel;
- if the armature is MHX or Rigify, it automatically adds the bone collections to the Armature panel;
- Global settings for modifiers. This checks which modifiers are currently available on Body/Outfits/Hair and add the respective Global properties. For instance, if the Body has a Triangulate modifier, this will be added as Global setting for the Body.
- it adds Body Custom Properties with names initial part "MustardUI Bool - " and "MustardUI Float -". This option works only for Body Custom Properties, and not for Outfits or Hair.

Some other minor checks and additions are also set. All the settings imported with this operator can be changed in the Configuration menu.

The same button is available in some other places of the Configuration panel. These other Smart Check buttons only checks settings for the associated panel.

**Warning**: most of the Smart Check operations override available settings! Click on the button only if you can lose the options already set manually.

## MustardUI Naming Convention

See the [previous chapter](MustardUI-Naming-Convention) for more information.

## Presets

<img width="385" alt="Screenshot 2025-03-30 at 22 18 19" src="https://github.com/user-attachments/assets/e6c0c7b3-2249-444f-b2a7-b5c7e56b74ca" />

If some options are used often to configure some models, it is also possible to add presets that can be recalled on any other model configuration. It does not save Body Sections, Outfits collections, Armature bone collections, Physics items, Links and Custom properties.


