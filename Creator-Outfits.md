The panel is divided into the following sections:

* [General Settings](#general-settings)
* [Optimization Settings](#optimization-settings)
* [Outfits List (How to add Outfits)](#outfits-list-how-to-add-outfits)
* [Thumbnails](#thumbnails)
* [Global Properties](#global-properties)
* [Custom Properties](#custom-properties)
* [Extras](#extras)

Additional features:

* [Mask Support](#mask-support)

## General Settings

<img align="right" src="https://github.com/user-attachments/assets/46e5fd82-5684-4ad2-bdde-df072c4a59c5" width="270" alt="Global Properties"/>

In this section, you can configure some general outfit settings:

* **Nude Outfit**  
  Enable or disable the Nude "outfit" in the Outfits list. Useful for SFW models.

* **Physics Support**  
  Adds a physics button near all outfit pieces with Cloth, Soft Body, or Collision modifiers. The physics frames of outfits are affected by changes in the Cache panel (if enabled).

> [!NOTE]
> Physics support via Surface Deform can be added to a **single** outfit directly from the Outfits panel. This is the same feature available in the [Physics](Creator-Physics#setup-outfit-physics-tool) panel, but it sets up the physics for just one outfit instead of all of them.

* **Add Objects in Sub-collections**  
  Includes sub-collections of the main outfit collection when creating the list of outfit pieces.

## Optimization Settings

<img align="right" src="https://github.com/user-attachments/assets/b45c21b1-8b4b-439d-bc56-9347f625114d" width="270" alt="Global Properties"/>

These options allow MustardUI to optimize outfit performance when outfits are switched on/off. Tested to improve performance, especially with many outfits:

* **Disable Armature Modifiers on Switch**  
  Disables Armature modifiers when the outfit is not in use.

* **Disable Heavy Modifiers on Switch**  
  Disables heavy modifiers (Smooth Correction, Subdivision Surface, Shrinkwrap) on switch.

* **Disable Shape Keys (and Drivers) on Switch**  
  Disables shape keys and their drivers when the outfit is not active.

* **Update Drivers on Switch**  
  Updates drivers on switch. Recommended to keep enabled unless switching outfits causes driver issues. This doesn’t affect viewport performance but may speed up outfit visibility operators if disabled.

> [!NOTE]
> Some options require manually switching an outfit in the list (out of Configuration mode) to apply optimizations. For Extras outfits, you may need to make them visible and then hidden again. This procedure should be done only once after enabling optimization features.

## Outfits List (How to add Outfits)

To add an outfit:

1. Right-click on a Collection containing the outfit pieces.
2. Click **Add Outfit**.

![Screenshot 2023-11-07 225805](https://github.com/Mustard2/MustardUI/assets/60780948/8508c766-beb5-4bfb-a1fa-7254e022e341)

The outfit will then appear in the list and be visible in the UI.

> [!TIP]
> Outfits can be selected directly while in **Configuration mode**, without switching back to user mode. This makes it more convenient to add Custom Properties or tweak settings for a specific outfit without having to go back and forth between user and configuration modes.

<img src="https://github.com/user-attachments/assets/b33c2f90-c2d2-4dfe-a3f5-dbda2f0ea6ea" />

Available buttons:

* Move outfits up/down in the list (affects UI order).
* Rename the outfit (see [MustardUI Naming Convention](MustardUI-Naming-Convention) at the bottom).
* **X Button**: Removes the outfit from the UI.
* **Trash Button**: Removes **and deletes** the outfit, including its collection and objects from the Blender file.

When an outfit is selected in the list, a **Hair** can be assigned to it: the Hair is switched automatically when the user selects that outfit.

> [!TIP]
> The [Outfits tools](Model-Toolkit-Outfits) of the Model Toolkit can add new outfits to the model in one step, transferring weights and Shape Keys from the body and fitting them to it. They can also export outfits to share them with other models.

## Thumbnails

<img width="377" alt="" src="https://raw.githubusercontent.com/wiki/Mustard2/MustardUI/images/config-outfits.png" />

The **Outfits List** setting chooses how the Outfits list is shown to the user:

* **List** — a drop-down list with the outfit names (default).
* **Thumbnails** — a grid of image previews. **Preview Scale** sets their size in the UI.

With Thumbnails, a **Thumbnail** image can be set for each outfit (and for the Nude outfit, if enabled), when it is selected in the Outfits list. The image can be opened from a file, or rendered with the render button next to it. **Render All Thumbnails** renders the previews of all the outfits at once.

The thumbnails are rendered from the scene Camera (or from the 3D Viewport view, if **Use Scene Camera** is disabled), with Solid, Texture or EEVEE shading, and stored as images packed in the .blend file. The **Resolution** of the image can be chosen: larger values give sharper previews at large Preview Scales, but increase the file size.

## Global Properties

Global properties work like the [Body section](Creator-Body#global-properties), allowing quick enabling/disabling of selected settings for all outfits.

<img src="https://github.com/user-attachments/assets/92c90199-9c36-4816-84fa-7e2d103a155a" />

## Custom Properties

You can add additional properties to the outfits by right-clicking on any Blender property. Options are similar to [Model Custom properties](Creator-Model#custom-properties):

![Custom Properties Menu](https://i.ibb.co/L8tpjPn/custom-props-settings-outfits-global.png)

After adding custom properties, a panel appears with similar settings to the Body Custom properties.

![Custom Properties Panel](https://i.ibb.co/fp4R58Y/custom-props-settings-outfits.png)

As for Model Custom Properties, it is also possible to link several properties in order to control them with one unique property.

### Single Custom Properties Settings

<img width="641" height="392" alt="" src="https://github.com/user-attachments/assets/d0ded908-559a-45ff-9df7-cce6feeb2254" />

Some settings are self-explanatory for individual custom properties. Some particularly useful options are:

* **Force type**  
  FLOAT properties to behave as INT or BOOLEAN.

* **Actions on Switch**  
  Sets the value of the custom property automatically when the outfit (or outfit piece) is shown or hidden:
  * **Action on Show** — value set when the outfit is shown.
  * **Action on Hide** — value set when the outfit is hidden. A locked outfit piece that stays visible keeps its Value on Show instead.

  For each action, the value can be the **Max**, **Min** or **Default** value of the property, or a **Custom** value (clamped to the limits of the property). Float, Int and Bool properties are supported. The same options are available for [Hair](Creator-Hair#custom-properties) custom properties.


## Extras

Extras are collections of objects not affected by outfit selection.  
The same procedure for additional properties can be applied to Extras objects.

The following settings are available:

* **Group by Sub-collections**  
  If there are sub-collections in the Extras Collection, these will be grouped in the UI.

> [!TIP]
> The **Group by Sub-collections** setting might also help to improve performance, especially in models with several Extras Objects. Instead of enabling a unique collection with several Objects (case with just one collection for Extras), the UI enables only the ones with the requested Objects.

## Mask Support

Masks can be activated based on which outfit piece is visible.  

To use this feature:

* Name your Mask modifiers to include the **full and exact Object name** of the outfit piece.
* If one Mask modifier serves different Outfits, add all the **exact Object Outfit names separated by `|`**.

![Mask Support Example](https://github.com/Mustard2/MustardUI/assets/60780948/d30f5f7d-8514-4387-ac09-d57c325b5cd5)
