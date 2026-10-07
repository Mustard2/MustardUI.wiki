<img width="377" alt="" src="https://raw.githubusercontent.com/wiki/Mustard2/MustardUI/images/config-tools.png" />

## Tools Options

In this section you can enable different tools that might be useful for the users. These are:

* **Simplify**  
  This tool disables all the Blender features that might be useless when animating, to improve performance.

* **Lip Sync**  
  Tool to create a viseme lip sync animation from text. During configuration it is necessary to specify:
  - **Type** — whether the visemes are **Shape Keys** on the Body, or custom properties used as **Morphs** (in this case, also the **Source** object holding them).
  - **Prefix** — prefix of the viseme shape keys/custom properties. The viseme name is appended to it: `AA`, `EE`, `EH`, `ER`, `F`, `IH`, `IY`, `K`, `L`, `M`, `OW`, `S`, `SH`, `T`, `TH`, `UW`, `W` (e.g. `facs_ctrl_vAA` with the default `facs_ctrl_v` prefix).
  - **Substitutions** — drive a viseme with another viseme's shape key/custom property, e.g. `AA:EH, IY:EE`. Useful when a viseme is missing or broken.

* **Auto-Breath**  
  Tool to animate a bone controlling the breath.

* **Auto-Blink**  
  Tool to animate the blink of the eyelids using a random generator. During configuration it is necessary to specify the type of the property driving the blink (Diffeomorphic Morph or Shape Key), and the name of the morph/shape key.

* **Lips Shrinkwrap** (MHX and ARP)  
  Tool to shrinkwrap the lip bones to a user selected Object. An additional Object (or the same) can be used to add some friction effect on the lips.