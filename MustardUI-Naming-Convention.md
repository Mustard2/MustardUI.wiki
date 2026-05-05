Even if not strictly necessary, it is highly advised to use the MustardUI naming convention to set up the objects names and the outfit collections. This option is enabled by default, but it can be disabled in the Configuration menu.

## Conventions

- **Outfits**

  The single outfit should be in a collection named as `model_name + ' ' + outfit_name`, where the model_name variable is the Model Name you will need to set in the first steps of the Configuration. All the parts of the outfit should be put inside the collection and named as the collection with the addition of " ' - ' + outfit_part_name". The same name structure can be used for Armatures. For instance, if the model name is Honoka and the outfit name is School, the structure should be like

![](https://i.imgur.com/P8gAHMt.png)

- **Hair**

  Similarly for the hair, `model_name + ' ' + hair_collection_name + ' - ' + hair_name`.

- **Physics Items**

  Physics Items should contain the name of the model, and a space.

> **Note:** If you choose to use MustardUI Naming Convention, all outfits and hair objects should follow the conventions for a correct visualization of the names in the UI.

## Renaming Tool

A tool is available to quickly rename the Outfits with MustardUI Naming Convention. In Configuration mode, you can right click on any collection (even if not already added as Outfit), and select Rename Outfit.

A tool will appear that will try to infer the name of the outfit pieces from the Outfit name provided. This is created with some standard and fixed rules, which might not apply in any case. If the guessed names are not correct, it is possible to quickly change the name of the single outfit pieces directly from the tool.

See the image below for more details on how it works.

![Dec-06-2025 01-43-10](https://github.com/user-attachments/assets/037eb0fc-8a68-45a1-90ca-7d7793098f0f)