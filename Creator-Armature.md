<img width="272" height="327" alt="Screenshot 2026-05-05 at 22 22 05" src="https://github.com/user-attachments/assets/cdc91824-fea5-4533-b050-d0f4abbf2d38" />


The panel is divided in following sections.

* [General Settings](#general-settings)
* [Bone Collections (How to add to the UI)](#bone-collections-how-to-add-to-the-ui)

## General Settings

The following options are available:

* **Mirror from Collection Name**  
  If two bone collections are named with a matching left/right pattern, and this option is enabled, they appear in the UI one near the other. The supported patterns are the suffixes `.R`/`.L`, `_R`/`_L` and `R_`/`L_`, and the prefixes "Right" and "Left".

![image](https://github.com/Mustard2/MustardUI/assets/60780948/2f73213d-61bd-40f7-b8ac-644e24a46a5c)

![image](https://github.com/Mustard2/MustardUI/assets/60780948/b899d55b-72c9-4bf9-a671-06a73e157de9)

* **Rig External Panel** (MHX, ARP and Rigify)  
  If the model is of one of the supported types, the external panel to manage rig properties (e.g., IK/FK) can be added. This avoid the necessity for the user to install an additional addon.

## Generic IK/FK Snapper

For models that are **not** directly supported by the external panels (i.e. not standard MHX, ARP or Rigify), MustardUI can build a generic IK/FK snapper. This adds the IK/FK switch and snap buttons to the Armature panel so the user can switch and align the chains without installing the rig's original add-on.

> [!NOTE]
> The generic snapper relies on common rig patterns. On heavily customized rigs the automatic detection may need manual adjustments.

## Smart Check on unknown armatures

When running the [Smart Check](Creator-Smart-Check#smart-check), MustardUI auto-detects the Armature type. If the armature is not a standard MHX, ARP or Rigify rig, it is treated as **"unknown"** and the Armature panel is built using common bone-collection patterns, so even unsupported rigs get a usable panel as a starting point.

## Bone Collections (How to add to the UI)

In order to show a bone collection in the UI, click on the button near the layer name.

<img width="329" alt="Screenshot 2025-03-30 at 22 34 52" src="https://github.com/user-attachments/assets/7e1c35b1-49d3-45f2-b367-e140550548ab" />

Several options are available once a bone collection is selected in the list.

<img width="329" alt="Screenshot 2025-03-30 at 22 36 15" src="https://github.com/user-attachments/assets/a9e21aa1-0b3c-4b94-bd34-394f2ed02770" />

* **Advanced**  
  If enabled, this bone collection is shown only when the user enables Advanced options

* **Default**  
  when the Armature bones are reset in the Armature panel, bone collections flagged as Default are shown, while the others are hidden.

* **Outfit Switcher**  
  This option will enable automatic show/hide of layers depending on the visibility of the outfit piece selected. Note that if you only select a Collection, and the Object field is left void, the layer will be shown/hidden when accordingly to the collection visibility.

