# Miscellaneous Operators
## Reset 3D Cursor  
> dmr.reset_3d_cursor()  
- Resets 3D cursor to (0, 0, 0)  

## Zero 3D Cursor X  
> dmr.reset_3d_cursor_x()  
- Resets x coordinate of 3D Cursor  

## Toggle Edit Mode Weights  
> dmr.toggle_editmode_weights()  
- Toggles Weight Display for Edit Mode  

## Play/Pause Animation  
> dmr.play_anim()  
- Toggles animation playback  

## Reload All Images  
> dmr.image_reload()  
- Reloads all images from files  

## Rename Node Input (May not save correctly)  
> dmr.rename_node_input(ioindex, newname)  
- Changes name of node input. (NOTE: may not keep changes after reloading file)  
	- **Target Input**: Name of input to rename *(enum)*
	- **New Name**: New name of input *(string)*

## Rename Node Output (May not save correctly)  
> dmr.rename_node_output(ioindex, newname)  
- Changes name of node output. (NOTE: may not keep changes after reloading file)  
	- **Target Output**: Name of output to rename *(enum)*
	- **New Name**: New name of output *(string)*

## Fix Filename Output  
> dmr.fix_filename_output()  
- Removes frame count from files exported from File Output Node  

## Set Crease  
> dmr.set_crease(crease)  
- Sets edge crease value for selected edges  
	- **Crease**: Value to set crease to *(float)*

