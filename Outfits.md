The panel is divided into the following sections:

* [General Settings](#general-settings)
* [Optimization Settings](#optimization-settings)
* [Outfits List (How to add Outfits)](#outfits-list-how-to-add-outfits)
* [Global Properties](#global-properties)
* [Additional Properties](#additional-properties)
* [Extras](#extras)

Additional features:

* [Mask Support](#mask-support)

## General Settings

In this section, you can configure some general outfit settings:

* **Nude Outfit**  
  Enable or disable the Nude "outfit" in the Outfits list. Useful for SFW models.

* **Physics Support**  
  Adds a physics button near all outfit pieces with Cloth, Soft Body, or Collision modifiers. The physics frames of outfits are affected by changes in the Cache panel (if enabled).

* **Add Objects in Sub-collections**  
  Includes sub-collections of the main outfit collection when creating the list of outfit pieces.

* **Additional Outfit Options**  
  Similar to Body additional options. You can name shape-keys and specific nodes to make certain options appear in the UI. This acts as a global switcher—if disabled, no additional options will be shown.

## Optimization Settings

These options allow MustardUI to optimize outfit performance when outfits are switched on/off. Tested to improve performance, especially with many outfits:

* **Disable Armature Modifiers on Switch**  
  Disables Armature modifiers when the outfit is not in use.

* **Disable Heavy Modifiers on Switch**  
  Disables heavy modifiers (Smooth Correction, Subdivision Surface, Shrinkwrap) on switch.

* **Disable Shape Keys (and Drivers) on Switch**  
  Disables shape keys and their drivers when the outfit is not active.

* **Update Drivers on Switch**  
  Updates drivers on switch. Recommended to keep enabled unless switching outfits causes driver issues. This doesn’t affect viewport performance but may speed up outfit visibility operators if disabled.

> **Note**  
  Some options require manually switching an outfit in the list (out of Configuration mode) to apply optimizations. For Extras outfits, you may need to make them visible and then hidden again. This procedure should be done only once after enabling optimization features.

## Outfits List (How to add Outfits)

To add an outfit:

1. Right-click on a Collection containing the outfit pieces.
2. Click **Add Outfit**.

![Screenshot 2023-11-07 225805](https://github.com/Mustard2/MustardUI/assets/60780948/8508c766-beb5-4bfb-a1fa-7254e022e341)

The outfit will then appear in the list and be visible in the UI.

![Outfit UI example](https://github.com/Mustard2/MustardUI/assets/60780948/09a1777e-fd9b-4466-91fe-af7215677e48)

Available buttons:

* Move outfits up/down in the list (affects UI order).
* Rename the outfit (see [MustardUI Naming Convention](MustardUI-Naming-Convention) at the bottom).
* **X Button**: Removes the outfit from the UI.
* **Trash Button**: Removes **and deletes** the outfit, including its collection and objects from the Blender file.

## Global Properties

Global properties work like the [Body section](Body#global-properties), allowing quick enabling/disabling of selected settings for all outfits.

![Global Properties](https://github.com/Mustard2/MustardUI/assets/60780948/8ea76b19-763a-458b-b708-eef9c8cec402)

## Custom Properties

You can add additional properties to the outfits by right-clicking on any Blender property. Options are similar to [Body Custom properties](Body#custom-properties):

![Custom Properties Menu](https://i.ibb.co/L8tpjPn/custom-props-settings-outfits-global.png)

After adding custom properties, a panel appears:

![Custom Properties Panel](https://i.ibb.co/fp4R58Y/custom-props-settings-outfits.png)

Options include:

* **Custom Properties Smart Check**: Automatically detect and add properties.
* Modify order, delete properties, and adjust settings.

As for Body Custom Properties, it is also possible to link several properties in order to control them with one unique property.

### Single Custom Properties Settings

<img width="641" height="392" alt="Screenshot 2026-01-20 at 22 11 12" src="https://github.com/user-attachments/assets/d0ded908-559a-45ff-9df7-cce6feeb2254" />

Some settings are self-explanatory for individual custom properties. Some particularly useful options are:

* **Force type**  
  FLOAT properties to behave as INT or BOOLEAN.

* **Actions on Switch**  
  When set to **Enable/Disable**, the custom property will automatically be set to its maximum value or 0, respectively, when the outfit or outfit piece is switched on or off.


## Extras

Extras are collections of objects not affected by outfit selection.  
The same procedure for additional properties can be applied to Extras objects.

## Mask Support

Masks can be activated based on which outfit piece is visible.  

> To use this feature, name your Mask modifiers to include the **full object name** of the outfit piece.

![Mask Support Example](https://github.com/Mustard2/MustardUI/assets/60780948/d30f5f7d-8514-4387-ac09-d57c325b5cd5)
