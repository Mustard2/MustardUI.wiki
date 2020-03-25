# Tutorial

In this page you can find a tutorial on how to use the MustardUI. Most of the options are already self-explenatory. Also, hovering the mouse cursor over any option you can see more informations about what it does. In the following I will explain in more details how some of the properties/functionalities work.

## Body Settings

## Outfits & Hair Settings

This section of the UI is used to change the outfit rendered and some of their properties.

![](https://i.imgur.com/PmDHCct.png)

### Outfit list

In the first drop down-menu you can choose the outfit you would like to display on the character. After choosing that (obviously with the "Nude" option as an exception) a list of the outfit parts will appear. You can choose to enable/disable the single outfit parts clicking on the objects of the list.

**Note**: enabling/disabling outfit pieces will enable/disable them in both viewport and render mode.

**Functionalities:**
* Enabling/disabling outfit pieces will automatically enable/disable body masks (if available) to avoid clipping.
* If more texture options are available, a color selector will be available.
* Near every outfit piece there's also a lock icon (untoggled by default). Clicking on the lock you will "lock" the model, i.e. changing the outfit in the drop-down menu will not disable the locked outfit pieces. This can be useful if you want an outfit with some pieces from a different outfit. You can unlock the locked outfit pieces in the list of the model (clicking on the toggled lock) or in the list of the locked item that will appear under the main outfit pieces list (as you can see in the figure).

![](https://i.imgur.com/TF8hf2B.png)

### Outfit global properties

These outfit global properties affects the available oufits linked with the model. No other object will be changed by these properties. For instance, if you append external models to the scene, these will not be affected by these properties and you will have to enable/disable the modifiers manually in the mesh properties tab.

The available global properties are
* Smooth Correction: this modifier smooth the outfits mesh when they are posed. This can decrease the performance of the viewport, therefore if you experience viewport lag while posing, disable this. But remember to re-enable it before rendering, otherwise the outfit might clip with the body.
* Shrinkwrap: this modifier ensures that the outfit is always outside the body mesh, i.e. it does not clip with the body. This can decrease the performance of the viewport, therefore if you experience viewport lag while posing, disable this. But remember to re-enable it before rendering, otherwise the outfit might clip with the body.