In the **Body** properties, you can find all options related to the main character mesh and its shaders. The available tools and settings include:

- **Smooth Correction** (if available)  
  When enabled, this option can significantly reduce performance. It smooths the mesh when it is deformed by the armature or by modifiers placed before the Smooth Correction modifier in the modifier stack.  
  It is recommended to keep this option disabled during production and enable it only when final collision details are required (for example, skin interaction with outfits) or for rendering.  
  **Note:** It is extremely important to disable Smooth Correction before sculpting.

- **Normals Auto Smooth** (if available)  
  When enabled, this option may reduce performance. Starting from Blender 3.1, enabling this option also disables GPU subdivision for the body.  
  It is recommended to keep this option disabled during production and enable it only before rendering, if needed.

- **Subdivision Surface**  
  When enabled, this option significantly reduces performance. It smooths the mesh, with higher subdivision levels resulting in smoother geometry but a greater performance impact.  
  It is recommended to enable subdivision only when checking collision details (for example, skin interaction with outfits) or for final rendering.

> [!NOTE]
> The model-specific properties (e.g. shader options) and the **Eevee Optimized Normals** option are in the [Model](User-Model) panel.

