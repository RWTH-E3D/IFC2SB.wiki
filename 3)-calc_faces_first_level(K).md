 
> first level space boundaries 
* ### [remove_triangulation(ifc_faces)](https://github.com/jansetesen/IFC2SB/blob/master/src/Kernel_pre.cpp#L726)  
    > remove triangulation attached to faces, to reduce fusing time
* ### [fuse_original_faces(fuse, ifc_faces, faces_1st_level, fuzzy_tol, face_id_counter)](https://github.com/jansetesen/IFC2SB/blob/master/src/Kernel.cpp#L27)
    > `fuse` is an empty TopoDS_Shape declared in the scope of [calc_faces_first_level](https://github.com/jansetesen/IFC2SB/blob/b4f0d386f283460f11b00d7bf0830174b984be9b/src/Graph.cpp#L371) function and `list<cFace> faces_1st_level` is a member variable of Graph, which is also empty at the moment. `list<oFace> ifc_faces` is the list of original faces, from [prepare_faces](https://github.com/jansetesen/IFC2SB/wiki/2)-prepare_faces(K,-opening_shapes)). Every `oFace.face` (TopoDS_Face) in `ifc_faces`,  will be fused with the [General Fuse Algorithm](https://docs.salome-platform.org/latest/gui/GEOM/SALOME_BOA_PA.pdf#page=26), [BOPAlgo_Builder](https://dev.opencascade.org/doc/refman/html/class_b_o_p_algo___builder.html). Then for every `oFace` in `ifc_faces`, a list of shapes Modified from that `oFace.face` will be initialized. If the face was not modified: this face will be added to `faces_1st_level`. If face was modified into one or more new faces: all those modified faces that we have saved in the list mentioned above will be added to the `faces_1st_level`, but not the face that these new faces were modified from. This is done by `faces_1st_level.emplace_back(TopoDS::Face(shape from the list), &orig_face, face_id)` with the `cFace(TopoDS_Face face, oFace* ancestor, unsigned int id)` [constructor](https://github.com/jansetesen/IFC2SB/blob/b4f0d386f283460f11b00d7bf0830174b984be9b/src/cFace.cpp#L4). At the end, `fuse = builder.[Shape()](https://dev.opencascade.org/doc/refman/html/class_b_o_p_algo___builder_shape.html#af1d5815b12bd5c1b18acd321b45610c5)` will be set. The result of the General Fuse algorithm itself is a compound containing all split parts of the arguments and with this assignation, fuse is that compound.  
    > 
    > ![image](https://github.com/jansetesen/IFC2SB/assets/140166578/d89ab1de-a624-46e5-8ba1-81c9da1abd37)  

* ### [nullify_orig_faces(ifc_faces)](https://github.com/jansetesen/IFC2SB/blob/b4f0d386f283460f11b00d7bf0830174b984be9b/src/Kernel.cpp#L2761)  
    > For every oFace in ifc_faces, `oFace.face = TopoDS_Face()` will be set.  
* ### [number_of_faces_of_unknown_orientation(faces_1st_level)](https://github.com/jansetesen/IFC2SB/blob/b4f0d386f283460f11b00d7bf0830174b984be9b/src/Kernel_fac.cpp#L607)
    >  ``` 
    > if (Kernel::number_of_faces_of_unknown_orientation(faces_1st_level) == 0)  
    >      calc_faces_first_level_normals_known(fuse);  
    >  else  
    >      calc_faces_first_level_normals_unknown(fuse, K);  
    > ```  

***
At the end of `calc_faces_first_level(K)`, there is `list<cFace> faces_1st_level` that contains the result faces from fusion of the faces of the actual IfcBuildingElements (oFaces). And according to the number of faces of unknown orientation, [calc_faces_first_level_normals_known(fuse)](https://github.com/jansetesen/IFC2SB/wiki/3\)-i\)-calc_faces_first_level_normals_known(fuse)) or [calc_faces_first_level_normals_unknown(fuse, K)](https://github.com/jansetesen/IFC2SB/wiki/3\)-ii\)-calc_faces_first_level_normals_unknown(fuse,-K)) will be called.