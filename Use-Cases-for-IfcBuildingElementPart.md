After clicking on the diagramms use `Ctrl +` and `Ctrl -` to zoom in and out.  

In situations such as, when the main product has no shape representation of itself or only has a 2D Curve representation, which is not enough for shape generation, it should be checked if the main product is decomposed by part products. If yes, the shape representations of these part products can be added into a compound and be saved as the shape of the main product. For that, the usage of IfcOpenShell functions are very helpful:   

<a href="https://github.com/user-attachments/assets/535c7e9a-4d14-439e-b792-2b1f09ae8d79" target="_blank">
  <img src="https://github.com/user-attachments/assets/535c7e9a-4d14-439e-b792-2b1f09ae8d79" alt="Usage of IfcRepresentation functions drawio" style="width: 400px;"/>
</a>  

For the information source about IfcOpenShell functions, [see](https://ifcopenshell.github.io/docs/rst_files/class_ifc4x3__rc1_1_1_ifc_product.html).  


### An Example Case with IfcColumn and IfcBuildingElementPart
<a href="https://github.com/user-attachments/assets/a9f32ccb-5337-44a0-83b4-dca136d25528" target="_blank">
  <img src="https://github.com/user-attachments/assets/a9f32ccb-5337-44a0-83b4-dca136d25528" alt="IfcColumn_IfcBuildingElementPart drawio" style="width: 400px;"/>
</a>  
IfcColumn here has no shape representation of itself, thus the shapes from the related IfcBuildingElementParts should be used.  

### An Example Case with IfcWall and IfcBuildingElementPart
<a href="https://github.com/user-attachments/assets/c294752d-7769-4545-9aea-cf50f9e0ff52" target="_blank">
  <img src="https://github.com/user-attachments/assets/c294752d-7769-4545-9aea-cf50f9e0ff52" alt="IfcWall_IfcBuildingElementPart drawio" style="width: 400px;"/>
</a>   
IfcWall here has a shape representation of itself but is only 2D. Thus the shapes from the related IfcBuildingElementParts should be used.  

### An Example Case with IfcCovering and IfcBuildingElementPart
<a href="https://github.com/user-attachments/assets/7634eb0b-3385-4836-9f6c-677ce9ee189e" target="_blank">
  <img src="https://github.com/user-attachments/assets/7634eb0b-3385-4836-9f6c-677ce9ee189e" alt="IfcCovering_IfcBuildingElementPart drawio" style="width: 400px;"/>
</a>  
IfcCovering here has a shape representation of itself but is only 2D. Thus the shapes from the related IfcBuildingElementParts should be used. 

&nbsp;  

