## Simplify

The **Simplify** function can be used to disable most heavy features of the model that may not be necessary while animating. Some options only take effect when Simplify is enabled and **won’t be reverted** when disabling it.  

> [!TIP]
> Hover your mouse over each property to see a brief description without clicking.

### Key Options

- **Blender Simplify**  
  Uses Blender’s default Simplify. All subdivision modifier levels are lowered to the maximum specified in Simplify settings.

- **Affect Eevee Normals Optimization**  
  Improves performance in **Material Preview** viewport mode. For more information, see **Eevee Optimized Normals** in the Body Properties section.

- **Disable Morphs**  
  Disables the Morphs, as the [Morphs Main Switcher](User-Morphs#morphs-main-switcher). Available on all morph types.

- **Disable Physics**  
  Disables all physics modifiers, including collisions.

> [!NOTE]
> This option only works when Simplify is enabled, and the settings **are not reverted** when Simplify is disabled.

> [!WARNING]
> Enabling or disabling Simplify options may cause Blender to hang temporarily while updating the model.
