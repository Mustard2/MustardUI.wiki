## Appending in another project

**Note: this part does not apply for models with UI version >= 0.6.0. The UI script will be appended and run automatically. Remember to restart Blender after appending!**

If you are appending a model with the MusardUI and you want to have it also in the new project, you should append also the UI script. To do this
* firstly append the model (all the collections with the name of the character if you want all the outfits)
* redo an append, but this time append the mustard_ui.py file, which is located in the Text folder
* open a Text editor in Blender, open mustard_ui.py, check Register and then hit Run Script. Note that from Blender 2.83, the option to Register is in the upper Text menu.

![](https://i.imgur.com/OOCgdT8.png)