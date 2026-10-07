MustardUI provides two ways to bring up the UI for models in the scene. In the **Model Selection** panel, you can choose between these two options.

## Viewport Model Selection (Default)

<img width="271" height="86" alt="" src="https://github.com/user-attachments/assets/6da74a40-4ee9-4a09-82d7-ee90834eefd2" />

When **Viewport Model Selection** is enabled (blue as shown in the figure), the MustardUI panel displays the properties of the **currently selected Model** in the viewport. The model selection considers: model armature, its Body or its Object children, Outfits or Hair.  

This allows you to intuitively access the UI of any model selected in the scene, which is especially useful when multiple MustardUI models are present.

> [!NOTE]
> Selecting a model without a MustardUI created, will hide the MustardUI panel.

## Direct Model Selection

<img width="271" height="86" alt="" src="https://github.com/user-attachments/assets/d770c770-2856-49b7-9566-e6ebac2435d2" />

When **Viewport Model Selection** is disabled, **Direct Model Selection** is active. In this mode, the panel displays the properties of the selected model regardless of the object selected in the viewport.  

If multiple models are available, you can choose which model to display from the **Model Selection** panel.

## Clean and Remove models

<img width="377" alt="" src="https://raw.githubusercontent.com/wiki/Mustard2/MustardUI/images/user-model-selection.png" />

Next to each model in the list, two buttons are available (no Developer Tools needed):

- **Broom** — opens the [Clean Model tool](User-Performance#clean-model-tool), to make the model lighter.
- **Trash** — removes the MustardUI from the model. Its options allow to delete only the UI settings, or also the model Objects and Collections (optionally including data shared with other models).

> [!NOTE]
> These tools can be used only in Direct Model Selection, on the selected model.

### Troubleshooting

<img width="207" height="103" alt="" src="https://github.com/user-attachments/assets/5e8e3dec-31ac-4eff-8910-8e1643aa2f95" />

Sometimes, especially if models are manually deleted, some Armature data may become **dangling or corrupted**. These models are shown with an error icon.

> [!TIP]
> To remove a corrupted entry from the model list, click the **Broom** button next to it. This also automatically purges all unused data from the scene.

## Optimization (Experimental)

If **Experimental Features** and **Show Optimization in UI Panel** are enabled in the add-on settings, the Optimization level (Standard or Aggressive) can be switched from this panel. See [Automatic Optimizations](Automatic-Optimizations#optimization-level-experimental).
