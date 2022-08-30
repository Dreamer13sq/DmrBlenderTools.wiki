# Swing Params Editor
- An interface to open and edit swing xml files for Smush modding.
    - PRC to XML converter by BenHall-7 can be found here: https://github.com/BenHall-7/paracobNET/releases
    - Param Labels can be found here: https://github.com/ultimate-research/param-labels

*\*FAQ and Troubleshooting at bottom of page\**

# Install
1) Download the addon from the repository (Not included in releases yet)
2) In Blender, go to `Edit` > `Preferences` > `Add-ons`
3) Click `Install` on the top right of the Preferences window
4) Navigate to the `dmr_swingult.py` file. Select it and click `Install Add-on`
5) Enable the `Smash Swing Editor` addon
The panel can be found in the `3D View` > `SwingUlt`  
and `Properties' > 'Scene`

# Swing Edit Panel
![Panel](https://github.com/Dreamer13sq/DmrVBM-blender-to-gms2/blob/main/images/addon.png)

Use the "Swing Scene" panel to change active swing data or add new.  

Structs can be added, edited, and transferred from other swing data.  

Load data from XML file with the `Load From XML` operator.  

Export to XML file with the `Serialize` operator.  

# Scripting
Swing data can be modified using Blender's script editor.  
All data is stored in `Scene.swing_ultimate`.

Class information can be found on this page: 
Scripting example:


---

# FAQ and Troubleshooting  
### Rotation Key (Blender -> Smash)
* X -> Y
* Y -> X
* Z -> Z

### Valid Armature Checklist  
* All swing bones start with the "S_" prefix  
* Swing bone name is a valid string as defined in ParamLabels.csv found here: https://github.com/ultimate-research/param-labels  
* ALL swing bone chains end with a bone that has a "__null" suffix

### Troubleshooting
* "Battle loads but no swing bones physics are working"  
    * There is an invalid string in your exported file. Use the `Validate` operator to validate strings  
* "Game freezes when loading battle"  
    * A swing bone chain is missing a "__null" bone or
    * A swing bone entry has more param entries than number of bones in chain