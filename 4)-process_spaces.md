* ### identify_facade_space(spaces)  
    > get outer hull of building. The space that has the biggest volume in spaces will be set as the outer hull of the building by `space.is_facade=true` and `space->shell.Complement`, which complements the private member variable `TopAbs_Orientation myOrient` of the shell's `TopoDsShape`.  


* ### initialize_space_solid_classifiers(spaces)  
    > calculate solid classifiers of spaces used in point in shell operations. Every space object has `std::unique_ptr<BRepClass3d_SolidClassifier> classifier` as a private member variable. In this function these variables will be initialized with `classifier = std::make_unique<BRepClass3d_SolidClassifier>(shell)`. `BRepClass3d_SolidClassifier` is used to check if a point is inside or outside a solid body. For example one may use `classifier.Perform(const gp_Pnt& P, const Standar_Real tolerance)` with a sample point P=(x,y,z) to check if the sample point lies in that shell with the passed tolerance. The result can be found such as `classifier.State()==TopAbs_IN` or `TopAbs_OUT`. 

