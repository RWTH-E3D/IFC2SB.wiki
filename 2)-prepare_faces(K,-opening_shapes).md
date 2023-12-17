 
> original faces 
* ### [collect_original_faces(products, ifc_faces)](https://github.com/jansetesen/IFC2SB/blob/b4f0d386f283460f11b00d7bf0830174b984be9b/src/Kernel_pre.cpp#L417)  
    > save all faces of product shapes. `list<oFace> ifc_faces` is a private member variable of Graph and at the moment empty. For every product in products, [TopExp_Explorer](https://dev.opencascade.org/doc/refman/html/class_top_exp___explorer.html#details) searches for TopAbs_SHELL in the TopoDsShape of the product. And for every shell, `TopExp_Explorer` searches for TopAbs_FACE in that TopAbs_SHELL. If there are no TopAbs_SHELL found, then look directly for TopAbs_FACEs (this means adding non-shell faces). (These search processes are done with Topo class from the project). Then every face will be saved to ifc_faces by `ifc_faces.emplace_back(TopoDS::Face(face), &product, shell_id(from 0 increase one by one))` with the [oFace constructor](https://github.com/jansetesen/IFC2SB/blob/b4f0d386f283460f11b00d7bf0830174b984be9b/src/oFace.cpp#L4). oFace is for original Face. And those faces will also be added to the `list<oFace*> orig_faces` member variable of our `product`. `face.SetNormalStatus(FACE_NORMAL_KNOWN)` will be set for the faces, that have their product.valid true. 
![oFace](https://github.com/jansetesen/IFC2SB/assets/140166578/4533d18b-9bb6-4056-9c10-672aadd5e8ff)

* ### add_prism_faces(ifc_faces, face_offset_length, offset_entities)
    > adding extended faces to the ifc_faces but this code line never gets hit because the condition for this function to be called is `if (face_offset_length > 1.0e-6)`. And face_offset_length is set to 0 in the constructor of Graph. 

* ### K.create_void_filling_cuts_in_products(products, ifc_faces, opening_shapes, bool simplifyOpeningElement (false), model, settings)
    > for every product in products, that its product->VoidFillingElements is not empty, 
***
At the end of `prepare_faces(...)`, there is a **`list<oFace> ifc_faces`** which contains the original faces, also the faces coming from IFC file or derived from them by offsetting. These are the **faces of the actual IfcBuildingElements**.