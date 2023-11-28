### Duplicating models not working correctly

Duplicating a model inside a scene will not create a new instance of the drivers necessary to correctly drive custom properties.
In order to have another instance working as an independent model in MustardUI, do not duplicate an existing model in the scene, but Append a new one.


***

### The add-on does not activate

![image](https://github.com/Mustard2/MustardUI/assets/60780948/4f7b4444-37f2-4a8a-b70a-cad44c77e7b5)

Cloning the repository generates a .zip file with the wrong MustardUI folder name, as the name of the branch is appended.
Either download the [latest version](https://github.com/Mustard2/MustardUI/releases/latest) or rename the folder inside the zip to simply MustardUI.