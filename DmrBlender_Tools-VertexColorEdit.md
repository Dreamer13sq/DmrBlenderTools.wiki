# Vertex Color Panel

Found in `3D View > Mesh` when in `Edit Mode` or `Vertex Paint` Mode  
- Color property is independent of Vertex Paint's draw color
- Color can be "picked" from selected vertices or faces with the eyedropper button
- Set individual color channels of selected vertices or faces
- Displays Vertex Color UI List

![Vertex Color Panel Screenshot](https://github.com/Dreamer13sq/DmrBlenderTools/blob/main/images/tools_vertexcolor0.png)  

---

# Operators

## Select By Vertex Color  
> dmr.select_vertex_color(thresh)  
- Select similar vertices/faces by vertex color  
	- **Matching Threshold**: Threshold for color comparison *(float)*

## Set Vertex Color  
> dmr.set_vertex_color(mixamount)  
- Sets vertex color for selected vertices/faces  
	- **Mix Amount**: Amount to blend from old color to new color *(float)*

## Set Vertex Color Channel  
> dmr.set_vertex_color_channel(channelindex, channelvalue)  
- Sets vertex color channel for selected vertices/faces  
	- **Channel Index**: Color Channel to modify *(int)*
	- **Channel Value**: New value for color channel *(float)*

## Clear Alpha  
> dmr.vc_clear_alpha(clearvalue)  
- Sets vertex color alpha for selected vertices/faces  
	- **Clear Value**: New value for alpha channel *(float)*

## Pick Vertex Color  
> dmr.pick_vertex_color()  
- Gets vertex color from selected vertices/faces  

## Quick Dirty Vertex Colors  
> dmr.quick_n_dirty()  
- Creates new vertex color slot with dirty vertex colors  

## Merge Vertex Color Layer  
> dmr.merge_vertex_color(sourcelayer, mixamount)  
- Sets vertex color of selected vertices/faces of active layer to those of another  
	- **Source Layer**: Layer to take colors from *(enum)*
	- **Mix Amount**: Amount to blend from old color to new color *(float)*

## Move Vertex Color Data  
> dmr.vertex_color_move(direction)  
- Moves vertex color layer up or down on list  
	- **Direction**: Direction to move layer *(enum)*

## Sync Vertex Color Layers by Name  
> dmr.sync_vc_name()  
- Matches active and selected vertex color layers of selected objects to active object by name  

