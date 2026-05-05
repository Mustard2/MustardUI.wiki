MustardUI provides two ways to bring up the UI for models in the scene. In the **Model Selection** panel, you can choose between these two options.

## Viewport Model Selection (Default)

<img width="271" height="86" alt="Screenshot 2026-05-05 at 23 11 50" src="https://github.com/user-attachments/assets/6da74a40-4ee9-4a09-82d7-ee90834eefd2" />

When **Viewport Model Selection** is enabled (blue as shown in the figure), the MustardUI panel displays the properties of the **currently selected Model** in the viewport. The model selection considers: model armature, its Body or its Object children, Outfits or Hair.  

This allows you to intuitively access the UI of any model selected in the scene, which is especially useful when multiple MustardUI models are present.

> **Note**  
> Selecting a model without a MustardUI created, will hide the MustardUI panel.

## Direct Model Selection

<img width="271" height="86" alt="Screenshot 2026-05-05 at 23 11 46" src="https://github.com/user-attachments/assets/d770c770-2856-49b7-9566-e6ebac2435d2" />

When **Viewport Model Selection** is disabled, **Direct Model Selection** is active. In this mode, the panel displays the properties of the selected model regardless of the object selected in the viewport.  

If multiple models are available, you can choose which model to display from the **Model Selection** panel.

## Troubleshooting

<img width="207" height="103" alt="Screenshot 2026-05-05 at 23 12 53" src="https://github.com/user-attachments/assets/5e8e3dec-31ac-4eff-8910-8e1643aa2f95" />


Sometimes, especially if models are manually deleted, some Armature data may become **dangling or corrupted**.  

> **Note**  
> The Deletion and Cleaning tools can be used only in Direct Model Selection.

> **Tip**  
> To remove a corrupted entry from the model list, click the **Broom** button. This also automatically purges all unused data from the scene.
