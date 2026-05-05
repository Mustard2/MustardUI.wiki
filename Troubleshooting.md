# Custom Properties Error

<img width="385" height="178" alt="Screenshot 2026-03-21 at 16 45 21" src="https://github.com/user-attachments/assets/8d1320e9-7122-4ab0-98b3-5d91b0c57146" />

In some cases, the path stored in the Custom Properties might get corrupted. This can happen for instance if you rename the objects, materials or shape keys they are pointing to.

Most of the time, the issues are not impacting the functionalities, but might create issues if you use tools such as Rebuild Custom Properties and Clean Model, as they rely on the saved paths to correctly restore or remove the drivers.

The error is notified in both the Custom Properties list and in the single custom properties settings (from MustardUI 2026.4).

<img width="416" height="390" alt="Screenshot 2026-03-21 at 16 48 02" src="https://github.com/user-attachments/assets/b4c727d2-d90e-4f18-9489-dac70a32f409" />

## How To Solve the error

- Try to Rebuild the Custom Properties (enable Developer Mode in the addon settings) or click the Fix Path button (in the Custom properties tab, in Configuration mode). Most of the paths can be fixed with this procedure.

If the above operator does not work, you might want to correct the path for the remaining unfixed custom properties.

- Look at the path and try to understand what part might have been changed

> **Example**
>
> For instance
> 
> ```python
> bpy.data.materials["Tifa Head"].node_tree.nodes["Math.003"].inputs[1]
> ```
> 
> might have the wrong material name `"Tifa Head"`, or the node `"Math.003"` might have been renamed in the Shader editor.


- Click on the pencil icon on the right, and correct the path.

To speed up the debugging process, enable Python tooltips in Blender settings.

<img width="787" height="213" alt="Screenshot 2026-03-21 at 16 55 04" src="https://github.com/user-attachments/assets/a51ac449-28b6-4701-98db-55f61a7c2541" />

Which will allow to see the whole path of Blender properties if you put the model on top of that property.

<img width="339" height="70" alt="Screenshot 2026-03-21 at 16 56 29" src="https://github.com/user-attachments/assets/1e33aeb1-5b6b-4e3b-9073-6e682e141bcd" />


Moreover, you do not need to manually write paths (which can also lead to typos). Just right click on the property and copy the full data path.


<img width="227" height="339" alt="Screenshot 2026-03-21 at 16 56 03" src="https://github.com/user-attachments/assets/256a842a-341a-472b-9d2d-91243fb8b462" />

> **Important**: if you use this method, remove the last dot and the final path specification.
> 
> ```python
> # Copy-pasted from Copy Full Data Path: Wrong!
> bpy.data.materials["Tifa Head"].node_tree.nodes["Math.003"].inputs[1].default_value
> # Correct (stripped of the last specification)
> bpy.data.materials["Tifa Head"].node_tree.nodes["Math.003"].inputs[1]
> ```


