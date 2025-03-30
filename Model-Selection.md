MustardUI provides two ways to bring the UI for the models in the scene. In the Model Selection panel you can choose between these two options.

## Viewport Model Selection (Default)

<img width="272" alt="Screenshot 2025-03-30 at 23 09 35" src="https://github.com/user-attachments/assets/9cc47300-0f08-4c8b-88bf-48ce03473bd0" />

If the button Viewport Model Selection is enabled (blue as in the figure), the properties shown in the MustardUI panel are the ones of the currently Armature selected in Viewport. This option allows to intuitively call the MustardUI of the model selected in the scene, and it might be useful especially when multiple MustardUI models are available in the scene.

**Note**: Selecting any other type object, or an Armature without a MustardUI created, MustardUI will be hidden.

## Direct Model Selection

<img width="272" alt="Screenshot 2025-03-30 at 23 09 28" src="https://github.com/user-attachments/assets/69b61923-e0d8-427a-9f4f-dec23a8138f7" />

With the button disabled, the Direct Model Selection is enabled. With this option, a model properties are shown regardless of the object selected in Viewport. If more models are available in the scene, you can select the one to show in the UI from the Model Selection panel.

## Troubleshooting

<img width="345" alt="Screenshot 2025-03-30 at 18 44 02" src="https://github.com/user-attachments/assets/13a1faa3-08bf-4220-91f8-ee1d6d27072b" />

In some cases, especially if models are manually deleted from the scene, some Armature data might be in a dangling status. To remove a corrupted entry from the model list, simply click on the X button. Note that this button will also automatically purge all unused data in the scene.


