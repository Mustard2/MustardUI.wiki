## Optimize Modifiers

Having several Mask or Smooth Correction modifiers can impact the performance in Viewport. This tool uses Vertex Group Mix Modifiers to prepare a unique Vertex Group from the pre-optimization modifiers, to have just one Mask and one Smooth Correction Modifier in the scene.

> **Note**: The Smooth Correction is optimized considering the Iterations and Scale settings, using the Vertex Group Mix Modifier Influence property.

![](https://github.com/user-attachments/assets/313eca1f-c62a-4dea-b3d0-ad256fbc89ed)

## Optimize Shaders

Having several duplicate Shader Groups or Images can increase the memory consumption during rendering, and slowdown the shader compilation. This tool removed the duplicates.

> **Note**: Duplicates are flagged as such using an hashing algorithm that takes into account the nodes available for the Groups, or the image itself for the Images. This avoids potential false positive duplicates with methods that use just the name.

<img width="1334" height="973" alt="Screenshot 2026-05-16 at 15 42 30" src="https://github.com/user-attachments/assets/78b6be20-ead4-482b-be43-7ae06b5d2687" />
