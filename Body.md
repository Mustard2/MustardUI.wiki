The Body panel contains all the properties related to the main character mesh. You can organize them into **Global Properties**, **Custom Properties**, and **Sections**.

- [Global Properties](#global-properties)  
- [Custom Properties](#custom-properties)  
- [Sections](#sections)

## Global Properties

<img align="right" src="https://github.com/Mustard2/MustardUI/assets/60780948/6fc064f7-225d-4c3f-9cd7-b8c293e160ac" width="250" alt="Global Properties"/>

Global Properties control buttons in the UI that automatically switch on/off certain model settings.

> **Note:** Modifiers and Auto-Normals are switched off only for the current model.  

> **Note:** The **Eevee Optimized Normals** tool modifies the Normal nodes of all materials in the scene. It **should be disabled** when using Cycles to avoid rendering artifacts.

## Custom Properties

<img align="right" src="https://github.com/user-attachments/assets/cc6255b6-bf94-48a4-bea0-b4c6e4cd3642" width="250" alt="Custom Properties Menu"/>

You can add **Custom Properties** to the Body panel. To do this:

1. Enable **Configuration Mode**.
2. Right-click any Blender property. A menu like in the picture will appear.

Available options:

- **Add to MustardUI (Un-sorted)**  
  Adds the property to Body properties without assigning it to a section.

- **Add to _Outfit Name_**  
  Adds the property to a specific outfit. This is only available when selecting an outfit piece already added to MustardUI.

- **Add to MustardUI (Section)**  
  Adds the property to a section. You will be prompted to select the section. Only available if a section already exists.

- **Add to MustardUI Outfit/Hair**  
  Similar to the previous option, but assigns the property to a specific outfit or hair.

- **Link to Property**  
  Links the selected property to an existing MustardUI property.  
  Useful to create one UI control that modifies multiple linked properties. Only properties of the same type can be linked (e.g., BOOLEAN → BOOLEAN).

### Custom Properties Panel

<img align="right" src="https://i.ibb.co/wrnG5QG/custom-props-settings-body.png" width="250" alt="Custom Properties Menu"/>

After adding properties to MustardUI, you can modify them in the **Configuration menu**.

From this panel you can:

- Use **Custom Properties Smart Check** (magnifying glass icon)
- Modify the order of properties
- Delete properties
- Change settings based on property type, see panel below

Additional options:

- Show icons in the UI (not recommended if using sections)
- Sort properties by name instead of list order

### Custom Properties Single Property Settings

<img width="641" height="321" alt="Screenshot 2026-01-20 at 22 00 17" src="https://github.com/user-attachments/assets/4f2d9618-5e3d-4d05-9e98-65f8989c5f61" />

In this panel several settings related to single custom properties can be modified.

At the bottom, it is also possible to manually modify the path of the custom property.

> **Note**
> To apply the changes to the custom property path, rebuild the custom properties.

### Custom Properties Smart Check

This operator automatically adds properties from your materials or shape keys to the UI.

> **Requirements:** Follow the MustardUI naming convention for nodes/shape keys:
> 
> - **Shape Keys**:  
>   - `"MustardUI Float - PropertyName"` for float properties  
>   - `"MustardUI Bool - PropertyName"` for Boolean properties
> - **Material Values**:  
>   - Value node: `"MustardUI Float - PropertyName"` or `"MustardUI Bool - PropertyName"`  
>   - RGB node: `"MustardUI - PropertyName"` (for color)

## Sections

<img width="232" height="298" alt="Screenshot 2026-01-20 at 22 50 23" src="https://github.com/user-attachments/assets/a932234b-5037-4ec3-8929-26a8ed9d1ee5" />

Sections allow you to organize custom properties in the Body panel.

It is also possible to flag a Section as Sub-Section, which will be shown in the UI accordingly. This can be done only if there is a Section above the current in the Sections list. Moving any Sub-Section above the parent Section will disable its status of Sub-Section.

> **Note**  
  The section box appears only if at least one additional property has been added.

### Assign Custom Properties

<img width="515" height="322" alt="Screenshot 2026-01-20 at 22 50 35" src="https://github.com/user-attachments/assets/45098dc7-9527-41ec-859b-56cd922b00b3" />

With the Assign button as in the image, Custom properties can be assigned to Sections.

- Each property can belong to **only one section**.
- Properties not assigned to a section will appear in the default material/shape key list.

### Additional Options

- **Add Geometry Nodes**: Adds the body’s Geometry Nodes as sections with hide/show buttons.  
  Node attributes will also be listed as controllable properties.

<img src="https://github.com/Mustard2/MustardUI/assets/60780948/14b3688d-98a8-48e5-8a98-0e2e9ef6390e" alt="Geometry Nodes Section"/>
