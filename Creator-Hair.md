The Hair panel is divided into the following sections:

* [Hair Collection](#hair-collection)
* [Global Properties](#global-properties)
* [Custom Properties](#custom-properties)
* [Hair Switcher Collection](#hair-switcher-collection)
* [Particle and Curve Hair](#particle-and-curve-hair)


## Hair Collection

In this section, you specify the **Hair collection**, where all hair meshes (and optionally their armatures) should be placed.

The naming convention is as follows:  
- The Hair Armature should have the same name as the Hair collection.  
- The mesh object should be named with the pattern: `ObjectName Armature` (note the space before "Armature").  

If more than one mesh-armature pair is specified, a list of available Hair options will appear in the UI.

![image](https://github.com/Mustard2/MustardUI/assets/60780948/b70838d7-c766-4b91-84d8-cfcba3ce4bac)

> [!NOTE]
> An Armature is not required for each mesh object.


## Global Properties

Similar to the Body section, **Global Properties** allow you to quickly enable or disable selected settings for all hair in the UI.


## Custom Properties

Custom properties for hair work similarly to outfits.  
See the [Outfits guide](Creator-Outfits#custom-properties) for instructions on adding and managing custom properties.

**Actions on Switch** are also available for hair custom properties: the property value is set automatically when the hair is shown or hidden. See [Single Custom Properties Settings](Creator-Outfits#single-custom-properties-settings) for the available options.


## Hair Extras

Similarly to the Outfits, an Extras collection can be added to show Hair objects independently of the main Hairstyle (e.g., hats, beards, skin hair).


## Hair Switcher Collection

Some outfits may include a dedicated hairstyle (e.g., a helmet or hat). In this case, the standard hair can be hidden automatically.  

By setting the **Hair Switcher Collection**, all objects in it will disable the standard hair when active.

To simplify setup:  
- Drag and drop the object into the Hair Switcher Collection while holding **Ctrl** to link it.  
- This allows the object to function both as an outfit piece and as a hair switcher.

See the dedicated video for guidance: [Hair Switcher Demo](https://files.catbox.moe/e6dcd2.mp4)

> [!NOTE]
> Hair Switcher functionality works only for **mesh objects**, not armatures.


## Particle and Curve Hair

If particle or curve-based hair systems are present in the model, enabling the corresponding options will show them in the Hair section of the UI.

<img width="427" alt="" src="https://github.com/user-attachments/assets/14ca4e7f-1fb2-436a-bafb-a9c06c6eb02f" />

For **particle hair**, it is possible to enable hair simulations for specific particle systems.  
- To allow a system to simulate, rename the particle hair system with the suffix `Dynamic`.  
- Not all particle systems require physics simulation; only those ending with `Dynamic` will display the simulation button in the UI.

<img width="963" alt="" src="https://github.com/user-attachments/assets/2503274c-9218-45e1-b5e6-1a16886c4dd7" />
