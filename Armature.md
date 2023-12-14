The panel is divided in following sections.

* [General Settings](#general-settings)
* [Bone Collections (How to add to the UI)](#bone-collections)

## General Settings

The following options are available:
* **Mirror from Collection Name**: if two bone collections are named with last letters ".R" and ".L" or first letters "Right" and "Left", and this option is enabled, they appear in the UI one near the other.

![image](https://github.com/Mustard2/MustardUI/assets/60780948/2f73213d-61bd-40f7-b8ac-644e24a46a5c)

![image](https://github.com/Mustard2/MustardUI/assets/60780948/b899d55b-72c9-4bf9-a671-06a73e157de9)

## Bone Collections (How to add to the UI)

In order to show a bone collection in the UI, click on the pencil button near the layer name.

![Screenshot 2023-11-07 234014](https://github.com/Mustard2/MustardUI/assets/60780948/713898f9-c12a-4c24-91a8-c7164ec75bf3)

Several options are available once a bone collection is selected in the list.

![image](https://github.com/Mustard2/MustardUI/assets/60780948/66343265-704b-4e7f-9f4a-465fb24c2ee3)

* **Advanced**: if you want the layer to be shown only when the user enables Advanced options, check this
* **Outfit Switcher**: this option will enable automatic show/hide of layers depending on the visibility of the outfit piece selected. Note that if you only select a Collection, and the Object field is left void, the layer will be shown/hidden when accordingly to the collection visibility.

**Note**: The settings for the UI are not disabled if the bone collection is not visible in the UI, therefore always remember to click on the pencil button to add them.

## WARNING

At the moment, using the **Outfit Switcher** might create performance issues and error in the console. Unfortunately this is a [current Blender issue](https://projects.blender.org/blender/blender/issues/116061), and until it's fixes, I advise to pause the use of this functionality. See [this issue](https://github.com/Mustard2/MustardUI/issues/141) for more info.

