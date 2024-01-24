All face normals are known.  

* ### [update_half_edges(faces_1st_level)](https://github.com/jansetesen/IFC2SB/blob/master/src/Kernel_fac.cpp#L568)  
    > faces_1st_level get their non-seam half-edges from their face. The unordered halfedges map is a private member variable from class cFace and is at the moment empty. For every cFace in faces_1st_level, each TopAbs_EDGE that this cFace owns will be investigated. If the TopAbs_EDGE has its TopAbs_Orientation as TopAbs_FORWARD or TopAbs_REVERSED, the hash of that edge will be added to the halfedges map of related cFace. (This also means skipping seam edges, since seam edges have their orientations either as FORWARD or REVERSED.)
* ### [update_face_adjacencies(faces_1st_level, fuse)](https://github.com/jansetesen/IFC2SB/blob/master/src/Kernel.cpp#L317) 
    > create network of cFace-half edge-cFace. `TopExp:MapShapesandAncestors(fuse, TopAbs_EDGE, TopAbs_FACE, edgeFaceMap)` will be called. This explorer function searches through the compound fuse and for every TopAbs_EDGE, finds all of the TopAbs_FACEs that have a reference to that edge. This way, pairs of `<TopAbs_EDGE, list<TopAbs_FACE>>` will be saved to `edgeFaceMap`. Then, for every cFace in `faces_1st_level`: the list<TopAbs_FACE> in `edgeFaceMap` for every halfedge of that `cFace.ancestor` (its related oFace) will be written to the cFace list `cFace.adjacent_faces`.
    > 
    > [![OCCT Topology](https://github.com/jansetesen/IFC2SB/assets/140166578/b9cd083c-4de1-4172-bbed-bce2eff788fd)](http://cupofcad.com/2022/12/16/topology-in-occt-part-2/)  

