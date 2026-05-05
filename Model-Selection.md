MustardUI provides two ways to bring up the UI for models in the scene. In the **Model Selection** panel, you can choose between these two options.

## Viewport Model Selection (Default)

<img width="272" alt="Screenshot 2025-03-30 at 23 09 35" src="https://github.com/user-attachments/assets/9cc47300-0f08-4c8b-88bf-48ce03473bd0" />

When **Viewport Model Selection** is enabled (blue as shown in the figure), the MustardUI panel displays the properties of the **currently selected Model** in the viewport. The model selection considers: model armature, its Body or its Object children, Outfits or Hair.  

This allows you to intuitively access the UI of any model selected in the scene, which is especially useful when multiple MustardUI models are present.

> **Note**  
> Selecting any other object type, or an Armature without a MustardUI created, will hide the MustardUI panel.

## Direct Model Selection

<img width="272" alt="Screenshot 2025-03-30 at 23 09 28" src="https://github.com/user-attachments/assets/69b61923-e0d8-427a-9f4f-dec23a8138f7" />

When **Viewport Model Selection** is disabled, **Direct Model Selection** is active. In this mode, the panel displays the properties of the selected model regardless of the object selected in the viewport.  

If multiple models are available, you can choose which model to display from the **Model Selection** panel.

## Troubleshooting

<img width="345" alt="Screenshot 2025-03-30 at 18 44 02" src="https://github.com/user-attachments/assets/13a1faa3-08bf-4220-91f8-ee1d6d27072b" />

Sometimes, especially if models are manually deleted, some Armature data may become **dangling or corrupted**.  

> **Tip**  
> To remove a corrupted entry from the model list, click the **X** button. This also automatically purges all unused data from the scene.
