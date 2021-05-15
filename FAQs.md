# Frequenctly Asked Questions

* **What should I provide to the users of my models?**

Once the UI is successfully create, you can ask your users to download the add-on from [releases page](https://github.com/Mustard2/MustardUI/releases), and provide them the [tutorial page](Tutorial) where some of the main features are explained.

* **I found a bug, how can I contact you?**

You can obviously contact me on Twitter or Discord, but for MustardUI bugs I would highly advise to create a GitHub account and open an issue on the [Issue page](https://github.com/Mustard2/MustardUI/issues). This will allow a better tracking of all errors. And you can also propose new features!

* **Why an add-on? The script was a very clever implementation(?)**

The add-on is necessary to comply with the Blender standard of the scripts. In principle you can also provide it as a Registered script, but this might generate some problems if several versions of the MustardUI script are on the scene (e.g. when more characters with the MustardUI are available on the scene).

# Common Errors

If the UI is not working, check if you made some of the most common mistakes:
* if no additional option is found, it might be because the nodes has been renamed, but in the Label field instead of the Name field. Check the correct way to name a node as in the screenshot.

![](https://i.ibb.co/ZBYMqnv/8.png)

* if some errors appear in the additional options menu, remember that: if you make any change to the additional options (deletion, name change, type change, etc..), remember to click again on Check Additional Options to correctly modify them. In fact, in the image we deliberately left an error. That appear when MustardUI can not find a property (which was for instance modified, eliminated, etc..). To solve these issues, go back in the Configuration panel and click again Check Additional Properties.

![](https://i.ibb.co/98SqpsW/configuration-outfits-additiona-options.png)