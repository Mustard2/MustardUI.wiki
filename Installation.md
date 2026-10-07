Follow these steps to install the UI on your model correctly.

## How to install

There are two supported ways to install the add-on:

- **(Recommended)** Install it as a Blender extension, from the [website](https://extensions.blender.org/add-ons/mustardui/) or the Get Extensions panel in Blender's settings. This keeps the add-on updated automatically. [See the official guide for more on installing extensions.](https://extensions.blender.org/about/)
- Download the [latest version](https://github.com/Mustard2/MustardUI/releases/latest) from the Releases page and install it as a Blender extension or a legacy add-on. **Use only the .zip files from the Releases page: never the code from the repository.**

## Add-on settings

The add-on settings contain the following options:

* **Show Model Toolkit** — show the [Model Toolkit](Model-Toolkit) panel, with tools to edit any model.
* **Enable Quick Setup** — enable the [Quick Setup](Quick-Setup) on Armatures without a MustardUI.
* **Developer Tools (for Model creators)** — enable the Configuration mode and the other developer tools (see below). With Developer Tools, the **Limits of new Properties** setting chooses the minimum and maximum values given to new Float and Int [custom properties](Creator-Model#custom-properties).
* **Debug Mode** — print more messages in the console. Enable it only if you encounter problems.
* **Experimental Features** — unlock the experimental features, such as the [Optimization level](Automatic-Optimizations#optimization-level-experimental).

## Development Mode

* In the add-on's settings, enable **Developer Tools**.

![Screenshot 2023-11-07 221630](https://github.com/Mustard2/MustardUI/assets/60780948/723cebdc-9d20-4093-9745-a7bb36b50cac)

If you're in the Get Extensions panel, open the extension's details first.

<img width="670" alt="" src="https://github.com/user-attachments/assets/14f6d394-6c78-4c25-a88c-267f96ef61be" />

* **Click the model's armature** and the tab below should appear (press **N** in the viewport if the tabs aren't visible).

<img width="1003" alt="" src="https://github.com/user-attachments/assets/3ec6e3c8-bab7-4935-a1b7-c7826e384d0e" />

**Note:** the MustardUI Configuration panel appears only when no MustardUI is defined on the model yet. If one already exists, enabling Developer Tools shows the user panel instead.

If this is your first time installing the UI on your own model, **follow the configuration guide**: otherwise the UI won't appear to users.