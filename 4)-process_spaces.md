* ### identify_facade_space(spaces)  
    > get outer hull of building. The space that has the biggest positive volume in spaces will be set as the outer hull of the building by `space.is_facade=true` and `space->shell.Complement`, which complements the private member variable `TopAbs_Orientation myOrient` of the shell's `TopoDsShape`.  


* ### initialize_space_solid_classifiers(spaces)  
    > calculate solid classifiers of spaces used in point in shell operations. Every space object has `std::unique_ptr<BRepClass3d_SolidClassifier> classifier` as a private member variable. In this function these variables will be initialized with `classifier = std::make_unique<BRepClass3d_SolidClassifier>(shell)`. `BRepClass3d_SolidClassifier` is used to check if a point is inside or outside a solid body. For example one may use `classifier.Perform(const gp_Pnt& P, const Standar_Real tolerance)` with a sample point P=(x,y,z) to check if the sample point lies in that shell with the passed tolerance. The result can be found such as `classifier.State()==TopAbs_IN` or `TopAbs_OUT`. 

* ### remove_invalid_spaces(spaces, faces_1st_level)  
    > remove invalid spaces, e.g. railings hanging in the air. With the function `update_space_neighbourships`, `space.nbs` will be set. `std::set<Space *> Space::nbs` private member variable is short for "neighbours". And then every space in spaces except the facade space will be investigated. For that there are four criterias for a space to be invalid.  
    > * Criteria 1) space in space:  
    > For a random `gp_Point` in the investigated space, it will be checked with the classifier if it is also in any of the neighbour spaces. If yes, it means that the space is located within space and it will be set to trash.  
    > * Criteria 2) small volume:  
    > If `space.Volume() < 0.1`, it will be set to trash. 
    > * Criteria 3) surrounds a building element and not an air volume:  
    > Space is not the outer hull/facade and its shell has a volume < 0, which means that the shell normals are pointing inwards. It will be set to trash.  
    > * Criteria 4: consisting of one product only:  
    > has only faces from one product, which is impossible for a valid space. It will be set to trash.  
    >     
    > The cfaces in `faces_1st_level` that are belonging to space will be to "inner" (for ray tracing later) and "trash".  

* ### nonoffset_inner_or_coplanar_faces(faces_1st_level, faces_non_sb,true)  
    > adds the non-offset inner and coplanar faces to `faces_non_sb` by checking `!cface.IsOffset() && (cface.IsInner() || cface.IsCoplanar())`.      

* ### remove_trash_and_face_adjacency(faces_1st_level)  
    > remove trash faces and adjacency information of trashed faces  

* ### remove_inner_window_and_door_faces(faces_non_sb)
    > remove window and door faces occurring as inner or coplanar faces. This is done for bad situations where opening integration into wall did not work and faces prevent wall faces from unifying. All the cFaces with `if(cface.IsOpening() || cface.IsIfcClass("IfcWindow") || cface.IsIfcClass("IfcDoor"))` will be removed from `faces_non_sb`.

* ### unify_cFaces(faces_1st_level, bool close_filled_wall_holes)  
    > unify faces in faces_1st_level with adjacent faces (neighbours) from the same original face, (if they are from the same SB type). Faces that were already merged with another face are set to trash and then skipped, so that no multiple unifications are done. Finding which faces will be unified is done as followed: get all adjacent faces (not only next neighbour) of the face on all edges fulfilling the conditions starting from "this" face, find all faces from 1) the same original face with 2) the same sb type 3) same space behind 4) same material path 5) ... but "this" face won't be added to the list.  
    >    
    > ![image](https://github.com/jansetesen/IFC2SB/assets/140166578/a71eef0b-567e-4c3f-bb26-251d68a88d51)  
    >   
    > And then that `std::set<cFace *> faces_to_unify` will be unified with the source cFace with the Opencascade algorithm `ShapeUpgrade_UnifySameDomain`.  

* ### update_adjacence_map_after_unification(faces_1st_level)  

* ### remove_trash_from_spaces(faces_1st_level, spaces)  
    > remove the trashed faces from spaces before deleting the cfaces  

* ### remove_trash(faces_1st_level, faces_trash)  
    > deletes trash faces from faces_1st_level  

* ### reduce_edges_cFaces(faces_1st_level)  
    > merge colinear edges in faces with `ShapeUpgrade_UnifySameDomain` for each face in `faces_1st_level` (somehow it's not done by `unify_cFaces()`).  

* ### process_space_shells_for_export(spaces, bool skip_facade = false)  
    > process space shell for export as `IfcSpace`. Remove seam edges and rebuild the space with ` BrepTools_ReShape::Shape_Build_ReShape`. Then with `ShapeUpgrade_UnifySameDomain` unify faces of the space to get a solid closed space and unify edges. This function unifies faces or edges of the shape, which lie on the same geometry. Faces/edges are considered as `same domain ` if a group of neighbor(adjacent) faces/edges are lying coincident sufaces/curves. In this cade these faces/edges can be unified into one face/edge. UnifyFaces function tries to unify all possible faces/edges. The input shape can be of any shape type containing faces or edges, compsolid, solid, shell, wire, compound of any kind of shapes. The algorithm preserves the structure of the input shape. Such as giving the output as shell, if the input shape was a shell. As a summery this rebuild space shell is updated as the ` space.shell `. But because the space is given to this function at the beginning as pass by value, none of the changes effect the space itself. It only updates the ` space.shell `.
  
* ### site(model, settings, faces_1st_level, spaces, face_id_counter)  
    > split external (facade) faces by `IfcSite`. A site is a defined area of land, possibly covered with water, on which the project construction is to be completed.