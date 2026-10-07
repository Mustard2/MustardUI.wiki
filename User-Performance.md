## Optimization options

In the Outfit panel of the Configuration mode, you can find several options to enable optimization features. If there is no incompatibility, it is advised to turn them on, as they are disabled by default to avoid any confusion.

## Simplify

If the model provides this function, you can enable this feature. [More information in the dedicated user guide page.](User-Simplify)

If the model does not provide a Simplify panel, you can try to enable it yourself. [Check the Developer guide for more information.](Creator-Tools-Options)

## Clean Model tool

<img width="1263" alt="" src="https://github.com/user-attachments/assets/eb5db512-653a-4262-850b-5957d4f57567" />


This tool cleans some settings and meshes in order to make the model lighter. Note that using this tool might delete some features of the model.

You can find the Clean Model tool in the [Model Selection](User-Model-Selection#clean-and-remove-models) panel (Broom button next to the model, in Direct Model Selection). Developer Tools are not needed.

The tool settings are the following.

- Delete Outfits: check in the list the single Outfits to delete (**Check Outfits Not In Use** checks all of them, except the one in use). Delete Extras/Hair Not in Use: delete all the Extras/Hair except the ones selected in MustardUI. The tool completely deletes all data related to those objects, and purges the unused data (materials, images, ...) automatically.
- Remove Outfit/Hair Dangling Custom Properties and Physics Items: remove the custom properties and physics items left without their outfit or hair.
- Remove Null Drivers: remove the drivers whose expression is `0.0` or `-0.0`.
- Remove Body/Outfit/Hair Custom Properties: with this option you delete all custom properties of the selected categories from the UI. This will delete data only in the UI, and will not modify or delete any external object/property.
- Remove Morphs: if the model has the Diffeomorphic support enabled, and you have Diffeomorphic installed, you can remove all the Morphs from the model. This might solve some stuttering and performance problems of the model, at the price of not being able to use the Morphs anymore. The tool will try to preserve the face controllers if Remove Face Rig Morphs is disabled (although some bone based controllers might not work after cleaning). Similarly, the tool preserves the corrective morphs if you deselect the Remove Corrective Morphs option. Finally, since the tool do not delete shape keys associated to Morphs by default, you can also decide to Remove Shape Keys from the model.
- Remove Diffeomorphic Data: with this option you can delete all Diffeomorphic data on the model and the outfits. After using this option, you will not be able to use Diffeomorphic to import new outfits or morphs, and the Morphs panel will not be available in Diffeomorphic anymore. However, this tool do not remove Face controllers and Morphs. I advice to use this option before starting a still/animation to get some additional FPS (boost can vary from model to model), if you are sure that you do not need Diffeomorphic Tools anymore.