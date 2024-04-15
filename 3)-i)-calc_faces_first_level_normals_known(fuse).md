All face normals are known.  
* ### [correct_face_normals(faces_1st_level)](https://github.com/jansetesen/IFC2SB/blob/11a691d6118db7fc14c216e4038a063b59b2dc77/src/Kernel_fac.cpp#L6)  
    > If face normals were changed during fusing, correct them. For every cFace in faces_1st_level their face normal will be checked. If the CFace's normal status is `FACE_NORMAL_KNOWN`, then the cFace itself will be checked. If not, its `superface` will be checked. If it doesn't have a `superface`, its `ancestor` will be checked. And if it doesn't have that either the check will automatically return false. `ancestor` is an oFace, the first level cFace is generated from with the `fuse_original_faces` operation in `calc_faces_first_level`. By splitting a `superface` (a cFace from faces_1st_level), 2nd level cFaces are generated. So, `superface` is just the first level cFace, our second level cFace is generated from with the `clip_faces` operation in `calc_faces_second_level`. But at this point since there are no 2nd level faces yet, superfaces are irrelevant and all empty. In `prepare_faces` the function `Kernel::face_normal(const TopoDS_Face &face)` is called and the normal of a face is set to the normal itself, if `face.TopoDS_Shape::Orientation() == TopAbs_FORWARD` and is set to `normal.reversed()` if the `face.TopoDS_Shape::Orientation() == TopAbs_REVERSED`. And the desired normal (`fixed_normal`) is set same with the the function `Kernel::face_normal(const TopoDS_Face &face)`, if `FACE_NORMAL_KNOWN`. Or set to `gp_Dir()`, if `FACE_NORMAL_UNKNOWN`. But since here in `calc_faces_first_level_normals_known`, all normals are known this is also not relevant. Check will be done in the following steps: If the present face normal is not equal to the desired normal in an angular tolerance of ca. 89,9°, the orientation of underlying TopoDS_Face will be flipped, normal will be calculated again with the function `Kernel::face_normal`.  
* ### [update_half_edges(faces_1st_level)](https://github.com/jansetesen/IFC2SB/blob/11a691d6118db7fc14c216e4038a063b59b2dc77/src/Kernel_fac.cpp#L568)  
    > What a half edge means is explained in the dissertation, [page 35](https://publications.rwth-aachen.de/record/856693/files/856693.pdf/35) as followed: The frequency with which an edge is referenced by the edge path will be determined. In a closed, 2-manifold body, a linear edge is referenced by exactly two edge paths. According to Möbius' method, each edge has exactly two topologically oppositely oriented half-edges, each of which belongs to a different face.
    > 
    > ![Hülle (Shell)](https://github.com/jansetesen/IFC2SB/assets/140166578/6fdfb388-1e44-43e1-b987-f540e148b92a)
    > 
    > For example, edge E5 of the tetrahedron has two half-edges belonging to F2 and F3 respectively. The half-edge structure contains two copies of each edge, which are called half-edges. For each half-edge, its start node, its orientation, the associated face, the previous and next edge on the same face and its partner half-edge are stored. In this function `faces_1st_level` will get their non-seam half-edges from their face. The `unordered halfedges map` is a private member variable from class cFace and is at the moment empty. For every cFace in faces_1st_level, each `TopAbs_EDGE` that this cFace owns will be investigated. If the TopAbs_EDGE has its `TopAbs_Orientation` neither as `TopAbs_FORWARD` nor `TopAbs_REVERSED`, the hash of that edge will be added to the `halfedges` map of related cFace. (This also means skipping seam edges, since seam edges have their orientations either as FORWARD or REVERSED.) So basically `halfedges map <unsigned int edge_id, TopoDS_Shape edge_shape>` stores the halfedges a face has.  

* ### identify_enclosed_faces(fuse, faces_1st_level)
    > enclosed faces will be flagged as trash. Attention: Enclosed faces are faces that are inside another shell and adjacent to at least one of the shell faces, all other faces have to be found using hanging methods. For these cFaces SetIsTrash(true) and SetIsInner(true) will be set.

* ### nonoffset_inner_or_coplanar_faces(faces_1st_level, faces_non_sb)  
    > adds the non-offset inner and coplanar faces to `faces_non_sb` by checking `!cface.IsOffset() && (cface.IsInner() || cface.IsCoplanar())`.   

* ### [remove_trash(std::list<cFace> &cFaces, std::list<cFace> &cFaces_trash)](https://github.com/jansetesen/IFC2SB/blob/6fc8a6d4075597a5dbe84c2d344026fcf386d285/src/Kernel.cpp#L135)  
    > deletes the faces that are set as trashed. But the second parameter cFaces_trash is never used, whether a face will be deleted or not is determined from the ` IsTrash() ` attribute of the cFace object.

* ### [identify_duplicate_faces(faces_1st_level, ranks)](https://github.com/jansetesen/IFC2SB/blob/11a691d6118db7fc14c216e4038a063b59b2dc77/src/Kernel.cpp#L172)  
    > identify material-material faces by checking face normals of faces with same id (which were created during fuse, when two faces were coplanar). For each id belonging to a cFace in `faces_1st_level`, the cFaces that have this same id are grouped into lists. And these lists are saved to a `std::unordered_map<unsigned int id, std::list<cFace *> faces_with_same_id>`. The reason why this happened is that the hash of a TopoDS_Shape is computed from the TShape and the Location of the shape. The Orientation is not used. So coplanar faces can have same ID, even if they are oppositely oriented. Within lists of faces that share the same id, when there are more than one materialface in the same list (materialfaces / materialfaces + offsetfaces), all the offsetfaces will be set as trash and between materialfaces if their normals are all same, the face with the highest ranking (lowest number) will be kept and others will be set as trash and coplanar. But if their normals are different, all of them will be set as trash and coplanar.
    > 
    > ![Ranks of Faces](https://github.com/jansetesen/IFC2SB/assets/140166578/d1f2495d-17b6-494b-8007-ecb258c487c7)
    > 
    > When the list of faces that share the same id consist of only offsetfaces, keep only one if their normals are all same and set them all as trash if they are different. In order for a cFace to be a offset cFace, its `ancestor` oFace should be an offset oFace. If a cFace is not an offsetface, then it is a materialface. (at this point of the code there can be no offsetfaces according to the code)  

* ### nonoffset_inner_or_coplanar_faces(faces_1st_level, faces_non_sb)

* ### [remove_trash(std::list<cFace> &cFaces, std::list<cFace> &cFaces_trash)](https://github.com/jansetesen/IFC2SB/blob/6fc8a6d4075597a5dbe84c2d344026fcf386d285/src/Kernel.cpp#L135)  
    > deletes the faces that are set as trashed. But the second parameter cFaces_trash is never used, whether a face will be deleted or not is determined from the ` IsTrash() ` attribute of the cFace object.  

* ### [update_face_adjacencies(faces_1st_level, fuse)](https://github.com/jansetesen/IFC2SB/blob/master/src/Kernel.cpp#L317) 
    > create network of cFace-half edge-cFace. `TopExp:MapShapesandAncestors(fuse, TopAbs_EDGE, TopAbs_FACE, edgeFaceMap)` will be called. This explorer function searches through the compound fuse and for every TopAbs_EDGE, finds all of the TopAbs_FACEs that have a reference to that edge. This way, pairs of `<TopAbs_EDGE, list<TopAbs_FACE>>` will be saved to `edgeFaceMap`. Then, for every cFace in `faces_1st_level`: the list<TopAbs_FACE> in `edgeFaceMap` for every halfedge of that `cFace.ancestor` (its related oFace) will be written to the cFace list `cFace.adjacent_faces`.
    > 
    > [![OCCT Topology](https://github.com/jansetesen/IFC2SB/assets/140166578/b9cd083c-4de1-4172-bbed-bce2eff788fd)](http://cupofcad.com/2022/12/16/topology-in-occt-part-2/)  

* ### [remove_adjacency_by_orientation(faces_1st_level)](https://github.com/jansetesen/IFC2SB/blob/270796c297ca5d14ab06189460daa9ad4bb41a39/src/Kernel.cpp#L351)  
    > adjacencies are removed, if faces can not build a proper shell.  

* ### [identify_hanging_faces(faces_1st_level)](https://github.com/jansetesen/IFC2SB/blob/6fc8a6d4075597a5dbe84c2d344026fcf386d285/src/Kernel.cpp#L363)  
    > identify faces that don't have adjacent faces on all edges.  

* ### nonoffset_hanging_faces(faces_1st_level, faces_non_sb) 
    > adds the non-offset hanging faces to `faces_non_sb`

* ### [find_spaces(faces_1st_level, spaces, space_id_counter)](https://github.com/jansetesen/IFC2SB/blob/270796c297ca5d14ab06189460daa9ad4bb41a39/src/Kernel.cpp#L406)  
    > For each cface in faces_1st_level, a `std::set<cFace*> spaceFaces` is initialized, which contains the `adjacentfaces` of that cFace and all the `adjacentfaces` of these adjacentfaces. With this set a space object is created by `spaces.emplace_back(space_id, spaceFaces, false)` with the constructor `Space(unsigned int _id, std::set<cFace *> &_faces, bool update_faces_after_sewing) : FirstLvl(_faces), id(_id)`. Then every cFace in that set will have their private member variable `cFace.space` set to a pointer to that space object. And the space will have its private member variable space.FirstLvl to the spaceFaces set.  