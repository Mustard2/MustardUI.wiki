# Common Issues

### Duplicating models not working correctly

Duplicating a model inside a scene will not create a new instance of the drivers necessary to correctly drive custom properties.
In order to have another instance working as an independent model in MustardUI, do not duplicate an existing model in the scene, but Append a new one.

### The add-on does not activate

![image](https://github.com/Mustard2/MustardUI/assets/60780948/4f7b4444-37f2-4a8a-b70a-cad44c77e7b5)

Cloning the repository generates a .zip file with the wrong MustardUI folder name, as the name of the branch is appended.
Either download the [latest version](https://github.com/Mustard2/MustardUI/releases/latest) or rename the folder inside the zip to simply MustardUI.

# Limitations

### Hierarchy for Outfits/Extras

The maximum hierarchy levels from the main parent is three childrens (children of children of children). This is to avoid cluttering the UI with unnecessary complex hierarchies. If you want to change this paramenter for your model, search and change MustardUI_RigSettings.objects_max_hierarchy_level from the Python console.

### Armature Sub-Collections

The sub-collections can be added to the UI only if they are at most at the second level. This is due to a Blender limitation on the UI.

![Screenshot 2025-02-01 225132](https://github.com/user-attachments/assets/14ee239c-47f6-4e92-b877-c7da5bade1d3)
