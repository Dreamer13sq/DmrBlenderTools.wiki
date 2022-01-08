# Bone Panel
Found in `3D View > Armature` when an armature is active 
- Shows active bone, bone's parent, and children
    - Connected bones will have solid line icons
    - Non-connected bones will have dotted line icons 
- Displays Armature Bones as UI List

# Bone Group Panel
Found in `3D View > Armature` when an armature is active 
- Displays Bone Group UI List
- Isolate button to hide all bones not in active bone group

![Armature Panels Screenshot ft. Misery](https://github.com/Dreamer13sq/DmrBlenderTools/blob/main/images/tools_armaturetab1.png)  

---

# Operators

## Apply Pose  
> dmr.pose_apply()  
- Applies pose in pose library to current armature pose  

## Replace Pose  
> dmr.pose_replace(allbones)  
- Overwrites pose in pose library with current armature pose  
	- **All Bones**: Replace pose for all bones *(bool)*

## Align Bone to View  
> dmr.pose_bone_to_view()  
- Sets Pose bone's location and rotation to Viewport's  

## Fix Right Bone Names  
> dmr.fix_right_bone_names()  
- Corrects newly created right side bones' names to their left counterpart  

## Bone Names by Position  
> dmr.bone_names_by_position(basename, locationtype, bonesuffix, reversedsort)  
- Set bone names by order in armature or order in parent-child chain  
	- **Format Name**: String used to insert interative name into. "\%" character is necessary *(string)*
	- **Location Method**: Method to sort bone names *(enum)*
	- **Bone Suffix**: String to append to the end of bone name *(enum)*
	- **Reverse Sort**: Reverse order of location method *(bool)*

## Select Bone by Index  
> dmr.bone_select_index(index)  
- Selects bone by index  
	- **Bone Index**: Index of bone to select *(int)*

## Select More Bones  
> dmr.bone_select_more()  
- Selects more connected child bones  

## Select More Parent Bones  
> dmr.bone_select_more_parent()  
- Selects more connected parent bones  

## Select Less Bones  
> dmr.bone_select_less()  
- Selects less connected child bones  

## Select Less Parent Bones  
> dmr.bone_select_less_parent()  
- Selects less connected parent bones  

## Isolate Bone Group  
> dmr.bone_group_isolate()  
- Hides all bones not in bone group. Unhides if only those in group are shown  

