# Pose Navigation Panel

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