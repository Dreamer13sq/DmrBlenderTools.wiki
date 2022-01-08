# Pose Operators
## Toggle Pose Mode  
> dmr.toggle_pose_all()  
- Toggles Pose Mode for all armatures  

## Toggle Pose Mode Parent  
> dmr.toggle_pose_parent()  
- Toggles Pose Mode for current armature or active object's parent armature  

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

