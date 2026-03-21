# Custom Properties Error

<img width="385" height="178" alt="Screenshot 2026-03-21 at 16 45 21" src="https://github.com/user-attachments/assets/8d1320e9-7122-4ab0-98b3-5d91b0c57146" />

In some cases, the path stored in the Custom Properties might get corrupted. This can happen for instance if you rename the objects, materials or shape keys they are pointing to.

Most of the time, the issues are not impacting the functionalities, but might create issues if you use tools such as Rebuild Custom Properties and Clean Model, as they rely on the saved paths to correctly restore or remove the drivers.

The error is notified in both the Custom Properties list and in the single custom properties settings (from MustardUI 2026.4).

<img width="416" height="390" alt="Screenshot 2026-03-21 at 16 48 02" src="https://github.com/user-attachments/assets/b4c727d2-d90e-4f18-9489-dac70a32f409" />

## How To Solve the error

When this error appears, you might want to correct the path.

- Look at the path and try to understand what part might have been changed

For instance

```
bpy.data.materials["Tifa Head"].node_tree.nodes["Math.003"].inputs[1]
```

might have the wrong material name, or the node might have been renamed in the Shader editor.


- Click on the pencil icon near on the right, and correct the path