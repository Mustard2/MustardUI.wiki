<img width="377" alt="" src="https://raw.githubusercontent.com/wiki/Mustard2/MustardUI/images/user-outfits.png" />

In this section, you can change outfits and their properties (both global and outfit-specific).  
On the left of the Outfits panel name, a main switcher to enable/disable all Outfits is available.

- **Outfits List**  
  This shows all available outfits, as a drop-down list or as a grid of thumbnails (if the model creator added them). Selecting one will display its individual pieces. Clicking on a piece name activates or deactivates it.  
  - Near the outfit name, a **cogwheel** may appear. Clicking it reveals properties that affect **all outfit pieces**.  
  - Another cogwheel may appear on each outfit piece, showing properties that affect **only that specific piece**.  
  - An **“unlocked” lock icon** is available for each piece. Clicking it keeps the piece active even if you switch outfits.  
    - “Locked” pieces appear in a separate list below the current outfit pieces.  
    - Clicking the **locked icon** removes the piece until you return to the outfit that contains it.

- **Import** button  
  Next to the Outfits list, the **Import** button adds outfits from another .blend file to the model, transferring weights and Shape Keys from the body and fitting them to it. See [Add Outfit from File](Model-Toolkit-Outfits#add-outfit-from-file).

- **Hair** button  
  If the model creator assigned a Hair to some outfits, this button switches the Hair automatically when changing outfit.

- **Extras**  
  This section contains outfit pieces that are not part of a set and can generally be used with other outfits (e.g., a pair of glasses). With Advanced settings and Physics enabled, a **Rebind** button next to each Extras piece rebinds the physics cages driving it.

- **Optimize**  
  In general, activating these properties may negatively affect performance.

> [!NOTE]
> For **Smooth Correction** and **Normals Auto Smooth**, the behavior is the same as in the **Body properties** section.
> The **Shrinkwrap** modifier prevents outfits from clipping in certain poses and can be disabled during production.
> **Mask modifiers** hide parts of the body mesh when specific outfits are active. It is recommended to disable them during production to improve performance.
