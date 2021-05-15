### You are following a tutorial for a legacy version of MustardUI (version 0.11 and below). If you are interested in the new version, go to [Installation and Configuration](Installation-and-Configuration).

# Installation and Configuration

**Updated to version: 0.10.4**

These are the steps to be followed in order to correctly install the UI in your model.

* Download the latest version of the UI (the mustard_ui_**model_name**.py file)
* Replace filename with the *lowered* name of the model (e.g. honoka or tifa)
* Open your model in Blender, and append the file

If this is the first time you are installing the UI, i.e. you are not updating it, **follow the configuration guide**, otherwise the UI will not work.

## Script

Open a text editor window in Blender, and open the mustard_ui_**model_name**.py (click on the book icon in the center of the upper part of the interface). Find the first lines and enter your model informations. You might also want to disable the options you wouldn't like to see in the UI or are not available in your model.

![](https://i.ibb.co/Qc3GL6R/7.png)

The options are
* _Model version_: if you use a versioning system for your model, you can put it here. If you don't, leave it blank and it won't be showed in the Information tab
* _List of the outfits_: in this list you can insert the list of the outfits of your model. The UI will check if they are available, and if not they won't be listed. The list of the outfit parts will be automatically generated. The "Nude" option will be automatically added.
**Note**: when you add new outfits, remember to add them in this list!
* _List of the hair styles_: the same for the outfits.**Note**: if only one hair syle is available, the hair style selection interface won't be shown.
* _List of the options_: with these, you can choose which options to show in the UI. **Note**: enable only the options which are available on your model.
* _List of the tools_: with these, you can choose to enable and show the tools. Be sure to use only the ones which are compatible with your model, otherwise the UI might not run correctly.
* _List of links_: if you have social network accounts, you can put their link here. This wil be shown in the Link tab.

## Objects and Nodes

Before running the script, you **must** rename the objects of your model in the following way.
* The rig should be in the format "model_name + "_rig". For instance, if the model name is "Kara", the name should be "Kara_rig" (upper first letter)
![](https://i.ibb.co/KbGfRgn/11.png)
* The body mesh name should be in the format "model_name + ' ' + Body". For instance, if the model name is "Honoka"
![](https://i.imgur.com/GGkqvX2.png)
* If you want to enable the Subsurface Scattering slider, be sure that the create a Value node and connect it to the Principled BSDF node which you want to. Rename this node to be Subsurface. Note that it's NOT needed to add this value node to all Body materials, and only the ones with it will be influenced by the slider.
![](https://i.ibb.co/ZBYMqnv/8.png)
* If you want to enable the translucency effect slider, use the node structure in the screenshot below. Remember to rename the Value node to Translucency.
![](https://i.ibb.co/17ZV31m/9.png)
* For the Smooth correction/Subdivision Surface modifiers, there's no need to rename anything, as the UI will find all the modifiers automatically. The same goes for the Smooth Correction/Shrinkwrap modifiers of the outifits.
* The single outfit should be in a collection named as "model_name + ' ' + outfit_name", where the outfit name should be the same you put in the outfit list you wrote in the previous configuration step. The parts of the outfit should be put inside the collection and named as the collection with the addition of " ' - ' + outfit_part_name". The same name structure can be used for Armatures. For instance, if the model name is Honoka and the outfit name id School, the structure should be like
![](https://i.imgur.com/P8gAHMt.png)
* The outfits materials should be renamed as "model_name + ' ' + outfit_name + ' ' + something_else". Remember that the outfit name should be the same you put in the outfit list you wrote in the previous configuration step.
![](https://i.imgur.com/29BUk6A.png)
* Similarly for the hair. Be careful about the Armature name which should not contain a '-'.
![](https://i.imgur.com/7gQ2sWc.png)
* To enable the color slider for different textures of the outfits part, use the node available on [Open3DLab](https://open3dlab.com/project/573/). Implement it as in the screenshot and rename it with "Texture Selector" inside the name. You should do this for very material of the outfit, and for every outfit which should have the slider. For instance
![](https://i.imgur.com/OhhITvW.png)
* To enable the tan and tan lines mechanics, add some values nodes to control your tan implementation and rename them as "Tan" and "Tan Lines". The same procedure can be applied for the "Makeup", "Runny Makeup", "Blush", "Wet", "Dirt", "Scratches".
![](https://i.imgur.com/jGDHJAK.png)
* To enable additional options for the single outfits, just rename your shape key or the Value node in any of that part of outfit material as "MustardUI Float - " + name of the property you want to show in the UI, if the property is float, or "MustardUI Bool - " + name of the property you want to show in the UI, if the property has a Boolean value.

## Run

To start the UI, go back in the text editor (mustard_ui.py). If you want the UI to always open when you load the model, check Register. From Blender 2.83, the option to Register is in the upper Text menu. Then press on the Start button, the button with the "play" shape near the script name.
![](https://i.ibb.co/fpwvQWp/10.png)
If you set up everything correctly, the interface should look like in the screeshots on Homepage of this wiki. If not, the first thing you might check is if you renamed everything correctly. If you think it's a bug, open an issue in this repository.

## Common Errors

If the UI is not working, check if you made some of the most common mistakes:
* the nodes has been renamed, but in the Label field instead of the Name field. Check the correct way to name a node as in the screenshot.
![](https://i.ibb.co/ZBYMqnv/8.png)
* if you still have problems setting up the UI, you can contact me on Twitter or Discord.