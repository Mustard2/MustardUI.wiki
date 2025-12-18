The panel is divided in following sections.

* [Hair Collection](#hair-collection)
* [Global Properties](#global-properties)
* [Custom Properties](#custom-properties)
* [Hair Switcher Collection](#hair-switcher-collection)
* [Particle and Curve hair](#particle-and-curve-hair)

## Hair Collection

In this section you can specify the Hair collection, where you should place all hair mesh (and eventually their armatures).

The naming convention in this case is the following: the Hair Armature should have the same name as the Hair collection and the name of the object associated + " Armature" (with the space!). If more than one mesh-armature pair is specified, a list of Hair will be shown in the UI.

![image](https://github.com/Mustard2/MustardUI/assets/60780948/b70838d7-c766-4b91-84d8-cfcba3ce4bac)

**Note:** it is not necessary to have an Armature for each mesh object.

## Global Properties

Similarly to Body, the Global properties add some options in the UI to quickly enable/disable the selected settings on the hair.

## Custom Properties

Similar to Outfits, [see the Outfits guide](Outfits#additional-properties).

## Hair Switcher Collection

<video width="320" height="240" controls>
  <source src="https://files.catbox.moe/e6dcd2.mp4" type="video/mp4">
</video>

When an Outfit has a dedicate hair style (e.g. an helmet or a hat), the standard Hair can be hidden. Setting this collection, all the Objects inside it will disable the standard Hair in favor of the Object itself.

To simplify the setup, drag and drop the Object on the Hair Switcher Collection by linking them (press Ctrl while drag and dropping in the collection). In this way you can have the Object as Outfit piece and as a Switcher for this hair functionality.

Note that this works only for Mesh type objects, not Armature.

## Particle and Curve hair

<img width="427" alt="Screenshot 2025-03-30 at 22 46 50" src="https://github.com/user-attachments/assets/14ca4e7f-1fb2-436a-bafb-a9c06c6eb02f" />

In case Particle or Curves hair are available in the model, with these options enabled, they appear on the UI in the Hair section.

<img width="963" alt="Screenshot 2025-03-30 at 22 44 52" src="https://github.com/user-attachments/assets/2503274c-9218-45e1-b5e6-1a16886c4dd7" />

In the Particle Hair case, it is possible to enable the Hair Simulation for some particle systems (as in general not all hair systems might need physics simulation). Rename the Particle Hair system with an ending Dynamic to enable the button in the UI.

