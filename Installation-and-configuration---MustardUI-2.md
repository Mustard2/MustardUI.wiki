# Installation

**Updated to version: 0.20.0**

These are the steps to be followed in order to correctly install the UI in your model.

* Download the latest version of the UI (the mustard_ui.py file)
* If you haven't, open Blender and install it as an add-on (remember to restart Blender after the add-on installation)
* Open your model, click on the armature of the character you want to add the MustardUI
* Press N to show the MustardUI configuration panel

![](https://i.ibb.co/0K0d0gJ/configuration-panel-whereto.png)

**Note:** the MustardUI Configuration panel is shown only if a MustardUI wasn't defined on the model. Otherwise the MustardUI panel will appear instead

If this is the first time you are installing the UI, i.e. you are not updating it, **follow the configuration guide**, otherwise the UI will not appear to users.

# MustardUI Naming Convention

Even if not strictly necessary, it is highly advised to use the MustardUI naming convention to set up the objects names and the outfit collections.

* The single outfit should be in a collection named as `model_name + ' ' + outfit_name`, where the model_name variable is the Model Name you will need to set in the first steps of the Configuration. All the parts of the outfit should be put inside the collection and named as the collection with the addition of " ' - ' + outfit_part_name". The same name structure can be used for Armatures. For instance, if the model name is Honoka and the outfit name is School, the structure should be like

![](https://i.imgur.com/P8gAHMt.png)

* Similarly for the hair. Be careful about the Armature name which should not contain a '-'.

![](https://i.imgur.com/7gQ2sWc.png)

# Configuration

In this section we show all the possible settings of the configuration panel, which appears as in the image when all the sections are collapsed.

![](https://i.ibb.co/VD24yBG/configuration-panel.png)

## General model settings

![](https://i.ibb.co/Bn4N9kg/configuration-compulsory-settings.png)

The first settings that should be set (they are compulsory) are
* Name of the model: the name of the model, which will be used by the model for various tools. It is important to use the same name as the one considered in the MustardUI Naming Convention (see previous section) to rename collections and objects.
* Model Body: the Object mesh used as body

In this section you can also find the **Settings Smart Check** tool. If MustardUI Name Convention is enabled, and you correctly defined the collections/outfits as explained in the section above, this tool will automatically scan the collections and the objects in order to quickly fill the settings. In other sections of this guide, we will tell what properties are automatically set. The tool can be run from the button in the figure.

![](https://i.ibb.co/Q9BsHLT/configuration-compulsory-settings-smartcheck.png)

## Body Options

* If you want to enable the Subsurface Scattering slider, be sure that the create a Value node and connect it to the Principled BSDF node which you want to. Rename this node to be Subsurface. Note that it's NOT needed to add this value node to all Body materials, and only the ones with it will be influenced by the slider.
![](https://i.ibb.co/ZBYMqnv/8.png)
* For the Smooth correction/Subdivision Surface modifiers, there's no need to rename anything, as the UI will find all the modifiers automatically. The same goes for the Smooth Correction/Shrinkwrap modifiers of the outifits.

* To enable additional options for the single outfits, just rename your shape key or the Value node in any of that part of outfit material as "MustardUI Float - " + name of the property you want to show in the UI, if the property is float, or "MustardUI Bool - " + name of the property you want to show in the UI, if the property has a Boolean value.

# Common Errors

If the UI is not working, check if you made some of the most common mistakes:
* if no additional option is found, it might be because the nodes has been renamed, but in the Label field instead of the Name field. Check the correct way to name a node as in the screenshot.
![](https://i.ibb.co/ZBYMqnv/8.png)