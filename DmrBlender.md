# Split and Mirror

- Operator to split active mesh in half along x-axis and create a mirror modifier at the top of the modifier stack.
    - Does not create cuts in mesh. Only deletes vertices.
- Selection takes into account vertices that overlap from one side to another.

### Example
1. ![Initial Object](https://github.com/Dreamer13sq/DmrBlenderTools/blob/main/images/quickmirror0.png)  
Initial object. Not mirrored.  

2. ![After Split and Mirror](https://github.com/Dreamer13sq/DmrBlenderTools/blob/main/images/quickmirror1.png)  
Object after Split and Mirror call.  

3. ![Preserved geometry](https://github.com/Dreamer13sq/DmrBlenderTools/blob/main/images/quickmirror2.png)  
Geometry not at middle seam is preserved.  


