In this section, you can find the available Morphs and the related tools. This panel contains different features:

- [Morphs Main Switcher](#morphs-main-switcher)
- [Morph Panel Tools](#morph-panel-tools)
- [Morph Settings](#morph-settings)
- [Presets](#presets)

<img width="242" height="141" alt="" src="https://github.com/user-attachments/assets/1d4cd2d7-97e3-455a-b205-96d0d1a1152b" />

## Morphs Main Switcher

The checkbox next to the **Morphs** panel name enables or disables morphs for the selected character, on any model (Diffeomorphic or not).

Enabling morphs can have a significant impact on performance. It is recommended to keep morphs disabled while creating the main body animation and enable them only when working on facial animations.

> [!NOTE]
> Disabling Morphs will deactivate all morphs currently enabled on the character, but their values will not be lost. When morphs are re-enabled, the previous values will be restored. While disabled, the morphs can not be changed, and the face rig driving them will not work.
>
> The model creator can exclude some morph sections from this (e.g. face morphs), so that they keep working when the Morphs are disabled.

## Morph Panel Tools

At the top of the Morphs panel, you can find a **Search** field to find the morphs by name, and several additional tools:

- **Filter**  
  Shows only morphs with a value different from `0`. This is useful for quickly identifying which morphs are currently active.

- **Restore**  
  Resets all morph values to their default value (or to the values of the [Default Preset](#set-preset-as-default), if set).

- **Settings**  
  Opens the [Morph Settings](#morph-settings) panel. It is available only when the Morphs are enabled.

- **Presets**  
  Opens the [Presets](#presets) panel.

## Morph Settings

<img width="377" alt="" src="https://raw.githubusercontent.com/wiki/Mustard2/MustardUI/images/user-morphs.png" />

The options applied when the Morphs are disabled, and some display options:

- **Mute Shape Keys**  
  - **All** — mutes all the shape keys of the disabled morphs. The model goes back to its base shape, for the best performance.
  - **Unused** — mutes only the shape keys of the disabled morphs with a null value. The model keeps its current shape: use this to keep the body shape set with the morphs while animating.

- **Mute Corrective Morphs**  
  When enabled, corrective morphs are muted when Morphs are disabled. Depending on the outfits used, disabling this option may reduce performance. If this occurs, consider removing outfits that are not used in the scene.

- **Mute Face Controls**  
  When enabled, face controllers (including FACS emotions) are disabled to improve performance.

  - If **Mute Face Controls** is disabled but **Mute Face Controls Bones** is enabled, performance impact will be minimal, but some bone-based controllers (such as jaw and eye controls) may not work correctly.
  - If **Mute Face Controls Bones** is also disabled, all face controllers will function correctly, but with a higher performance cost.

  Even with both **Mute Face Controls** and **Mute Face Controls Bones** enabled, their performance impact is generally lower than keeping all Morphs enabled.

- **Show Morphs Count**  
  Shows the number of morphs matching the search in the header of each morphs section. Disabled by default, as it slows down the UI on models with many morphs.

> [!NOTE]
> **Mute Corrective Morphs** and the **Mute Face Controls** options are available only on Diffeomorphic models.

## Presets

Morph Presets allow morph values to be saved, reused, and transferred as a single preset. This removes the need to manually reapply individual morphs when reopening files, updating models, or sharing configurations.

Presets follow Blender’s standard preset behavior and can be stored inside a `.blend` file or exported as a JSON file that can be reopened later.

<img width="240" height="204" alt="" src="https://github.com/user-attachments/assets/c3641ac3-eac5-4400-a77b-255acb94f3dc" />


### Uses

- Save and recall body, face, or expression morphs
- Transfer morphs to the same or a different model
- Share morph configurations using JSON files
- Distribute predefined morph setups with a model

When applied to a different model, only compatible morphs are used; missing morphs are skipped automatically.

### Creating a Preset

1. Set the desired morph values.
2. Create a new Morph Preset or export it as a JSON file.

The preset can be reapplied at any time or imported from a saved JSON file.

> [!NOTE]
>
> - Morph Presets only affect morphs that exist on the target model.
> - Presets do not create new morphs or modify the model’s structure.
> - Compatibility depends on morph naming and availability on the model where the preset is called.

### Apply a Preset

Use the Play button on the right to apply a Preset.

### Set Preset as Default

With the circle button, one of the Presets can be set as Default. When the Morphs are reverted, instead of resetting the values to 0, the values of this Preset are used instead. All the Morphs not available in the Default are set to 0 anyway.

### Transfer to Another Model in the Scene

With the right arrow button, a model can be selected to send the morph to.
