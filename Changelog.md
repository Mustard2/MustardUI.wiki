# Changelog

### 0.11.0 (28/07/2020)
- completely new custom properties UI
- added possibility to create color custom properties
- initial support for hair particles (only hide/show)
- new message when the parent tool is successfully run
- possibility to enable/disable all outfit global properties with one click
- fixed masks not correctly switching on/off when Mask button was enabled in some particular cases

### 0.10.4 (28/06/2020)
- added check for Outfits panel visibility (panel will not be shown if the model does not have outfits/more than one hair style/extras)
- fixed hair armature settings not being preserved when changing hair style
- fixed UI initialization error with hair not having an armature

### 0.10.3 (17/06/2020)
- additional options also in the locked outfits menu
- fixed wrong messages written on the console by the UI

### 0.10.2 (14/06/2020)
- fixed mask behaviour with locked outfits
- fixed locked outfits behaviour when unlocking pieces from the same outfit

### 0.10.1 (08/06/2020)
- fixed initialization error

### 0.10.0 (08/06/2020)
- added the possibility to show shape keys and materials properties independently for each piece of outfit
- fixed the "clear shapekey" tool in the Body Shape tool cleaning also other shape keys
- fixed the Lattice cleanup and install tools
- fixed some errors with the Physics tool

### 0.9.0 (06/06/2020) - Cumulative changelog
- added Physics tool with cloth physics compatibility
- added Body Shape tool (experimental) via Lattice modifications
- added Pre-Rendering Checks tool to help check some options before final rendering (especially for new Blender users)
- completely internal rewrite, for more compatibility with other scripts/addons and models. Moreover, more checks has been implemented, and the already available has been revisited
- new settings for experimental and advanced settings
- added new tools for resetting the UI, and optimize the viewport (use them only if there are problems!)
- tons of bug fixes

### 0.6.2 (12/05/2020)
- added website link

### 0.6.1 (09/05/2020)
- added nail varnish color picker option

### 0.6.0 (03/05/2020)
- added possibility to register the UI. For users, this means that the UI will now be automatically imported and register when appending a model. For model creators, there is a new tool in the maintenance tools that does that in one click
- internal change: now the properties are bound to the armature rather than the scene. This way it will be possible to use more characters with different MustardUI without incompatibilities

### 0.5.4 (01/05/2020)
- fixed hair armature layer switcher when more hair styles are available

### 0.5.3 (23/04/2020)
- added check for autorig armature in the shrinkwrap tool

### 0.5.2 (19/04/2020)
- subsurface scattering should now be set with a value node, called "Subsurface"
- fixed error preventing the addon to run if the Subsurface node was not inside the node tree of the body materials

### 0.5.0 (14/04/2020)
- added new bones parent tool
- added new armature layer switchers (only for auto-rig armatures)
- general interface improvements

### 0.4.1 (10/04/2020)
- the name of the UI now contains the name of the model

### 0.4.0 (07/04/2020)
- added lips shrinkwrap tool

### 0.3.3 (30/03/2020)
- fixed error which might occur using wet/dirt slider while the model is appended

### 0.3.2 (26/03/2020)
- added scratches and dirt sliders
- now also hair masks can be toggled on/off by the outfit choice
- fixed tanlines check
- fixed hair property context

### 0.3.1 (26/03/2020)
- fixed error that might occur during model and script appending

### 0.3.0 (25/03/2020)
- added check for outfits list (outfit list will be shown only if there are outfits available)
- added sudivision surface options for the body
- added smooth corr, shrinkwrap modifier and masks switchers for the outfits
- added debug mode (logs registered in the console)
- added link to the UI tutorial
- the UI now checks the value of the main options already stored in the model properties
- small changes to tabs naming

### 0.2.2 (22/03/2020)
- fixed the UI wrongly raising an error for not installed rig_tools
- fixed a Blender crash when switching outfits
- fixed memory problem with WM context (switched to scene)

### 0.2.1 (10/03/2020)
- added wet skin modifier
- now all the skin/modifiers are consistent in the node implementation (with value node)

### 0.2.0 (24/02/2020)
- added possibility to enable parts from different outfits
- new blush and makeup sliders
- initial implementation for maintenance tools
- bug fixes

### 0.1.3 (08/02/2020)
- added extras
- added link to GitHub repository of the UI
- fixed masks behaviour

### 0.1.2 (07/02/2020)

- full compatibility with masks
- possibility to choose the links in the options
- possibility to toggle on/off some properties of the UI

### 0.1.1 (06/02/2020)

- hair selection is not shown if the number of available hair styles is equal to 1
- the outfit parts are now sorted with their name
- the objects found by the UI now have an icon to better understand their type
- fixed the classes name warnings
- fixed an error with hair recognition

### 0.1 (05/02/2020)

- Initial version