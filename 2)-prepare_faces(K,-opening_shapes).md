 
> original faces 
* ### K.collect_original_faces(products, ifc_faces)  
    > `list<oFace> ifc_faces` is a private member variable of Graph and at the moment empty. For every product in products, `TopExp_Explorer` searches for TopAbs_SHELL in the TopoDsShape of the product. And for every shell, `TopExp_Explorer` searches for TopAbs_FACE in that TopAbs_SHELL. If there are no TopAbs_SHELL found, then look directly for TopAbs_FACEs (this means adding non-shell faces). (These search processes are done with Topo class from the project). Then every face will be saved to ifc_faces by `ifc_faces.emplace_back(TopoDS::Face(face), &product, shell_id(from 0 increase one by one))` with the oFace constructor. oFace is for original Face. And those faces will also be added to the `list<oFace*> orig_faces` member variable of our `product`. `face.SetNormalStatus(FACE_NORMAL_KNOWN)` will be set for the faces, that have their product.valid true. 


***
At the end of `prepare_faces(...)`, there is a `list<oFace> ifc_faces` which contains the original faces, also the faces coming from IFC file or derived from them by offsetting.