# Armature Operators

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

