* **I appended the model in another blend file, but the UI is not appearing!**

* * Make sure to follow these steps:
* * 1. after append, save the file and restart Blender. Then reopen the file where you appended the model. Now the UI will appear when you click on the armature
* * 2. if you want to always show the UI, and not only when you click on the armature: click on the model armature (any of the model bone either in Object or Pose mode), and be sure that Viewport Model Selection is disabled. For instance in the following image, Viewport Model Selection is enabled, click on it to disable (the button will be gray instead of blue)
* * ![](https://i.ibb.co/GQNzgcF/Cattura.png)

* **Do I have to install something?**

If the author of the model provide the mustard_ui.py script and register it, you don't have to install any addon. If you know the model provide a MustardUI and for some reason the mustard_ui.py file is not available in the Blender Text Editor list of files, you can install the UI as an add-on, downloading the latest version from the [releases page](https://github.com/Mustard2/MustardUI/releases). However, we highly encourage you to contact the model creator to report the missing script bug.

* **Can I modify the UI myself?**

Sure you can! The Configuration panel is in the Settings (if Maintenance Tools is enabled), you can click on UI Configuration and start modifying the UI. Remember to check the [Configuration guide](Installation-and-Configuration).

![](https://i.ibb.co/9Y7XfR8/configuration-button.png)

* **How can I generate a log file?**

To generate a log file, enable Maintenance tools in the Settings panel of MustardUI. A button called "Create Log file" will appear, that can be sent to the model provider for assistance.

![](https://i.ibb.co/8zVGjYB/Cattura.png)

