 
> opening_shapes is empty right now, it has to do with integrate_openings_into_walls.  
* ### [K.read_ifc_file(input, model)](https://github.com/jansetesen/IFC2SB/blob/master/src/Kernel_mod.cpp#L6)  
    > model is an IfcFile unique pointer. The input file from graph is moved/parsed to model.  
* ### [K.check_ifc_schema(model)](https://github.com/jansetesen/IFC2SB/blob/master/src/Kernel_pre.cpp#L6)  
    > identify the IFC schema of model with a member function of IfcFile and store it in kernel. Such as `ifcSchema=IFC4x2`.  
* ### [K.get_length_conversion_factor(model)](https://github.com/jansetesen/IFC2SB/blob/master/src/Kernel_mod.cpp#L397)  
    > according to its IFC schema, calculates the right conversion factor from meter to <prefix>-meter and the number of digits to round double for IFC-write, by searching through the model(IfcFile) for the entities that match the positional argument "IfcSIUnit" with the function `model->instances_by_type`. The IFC2SB tool calculates everything in meters. The standard precision of OCC is 1e-6m or 1e-3mm. Also if the IFC unit is mm, 1e-3 and 3 digits should be used. And if the ifc unit is m, 1e-6 and 6 digits should be used. (Or for km, 1e+3, and 9 digits.)  
* ### [K.geom_context_info(model)](https://github.com/jansetesen/IFC2SB/blob/master/src/Kernel_mod.cpp#L423)  
    > find the entities that match the positional argument "IfcGeometricRepresentationContext" in the IFC file that the model points to by searching through the file with the function `model->instances_by_type`. And print their IDs and info to the command line.  
* ### [K.find_relevant_products(model, include_entities, non_void_filling_products, ...(bools)...)](https://github.com/jansetesen/IFC2SB/blob/master/src/Kernel_pre.cpp#L220)  
    > `non_void_filling_products` is an empty string set in the scope of the `prepare_products` function for products, that are not void-filling products (e.g. walls) and the other arguments are private member variables of Graph. according to its IFC schema, find all the elements of include_entities in the input IFC file by searching through it with function model->instances_by_type and create an `IfcEntityList` from these elements. `IfcEntityList` is a class in IfcOpenShell. [include_entities](https://github.com/jansetesen/IFC2SB/blob/b4f0d386f283460f11b00d7bf0830174b984be9b/src/Graph.cpp#L44) are the Ifc classes to be included in the processing, already set in the program. Such as IfcWall, IfcSlab, IfcWindow, IfcDoor... From that `IfcEntityList`, elements that are non-void-filling (e.g. walls) are found and their Global IDs are saved to the `non_void_filling_products` set.  
* ### [K.generate_shapes_from_ifc_guids(model, settings, products, non_void_filling_products, ...)](https://github.com/jansetesen/IFC2SB/blob/master/src/Kernel_pre.cpp#L44)  
    > all the arguments except `non_void_filling_products` are private member variables of Graph. `geom_iterator` is an iterator that iterates on the input IFC file (IfcOpenShell literature). This `geom_iterator` is filtered with the Global IDs of `non_void_filling_products`. geom_iterator points to a geometrical object from IfcGeom::Element class (again IfcOpenShell literature). By going in order, `TopoDs_Shapes` of these geometrical objects are generated and these objects are loaded to the `list<Product> products` by products.emplace_back(geom_object->product(), geom_object->guid(), TopoDs_Shape) with the [constructor](https://github.com/jansetesen/IFC2SB/blob/b4f0d386f283460f11b00d7bf0830174b984be9b/src/Product.cpp#L4) `Product(IfcUtil::IfcBaseEntity *ifcproduct, std::string guid, TopoDS_Shape shape)`. Here geom_object->product() is reached through the member variable IfcUtil::IfcBaseEntity* product_ from the IfcGeom::Element class. `list<Product> products` is a private member variable of Graph, that includes Product class instances containing e.g. geometry of IFC products. Also, store aabb values of the building. [bounds_min](https://github.com/jansetesen/IFC2SB/blob/b4f0d386f283460f11b00d7bf0830174b984be9b/src/Graph.h#L106)= `geom_iterator.bounds_min()` (Minimum coordinates of AABB of all products) and [bounds_max](https://github.com/jansetesen/IFC2SB/blob/b4f0d386f283460f11b00d7bf0830174b984be9b/src/Graph.h#L109)= `geom_iterator.bounds_max()` (Maximum coordinates of AABB of all products), where AABB is the short for Axis‑Aligned Bounding Box.  
* ### [check_products(products, 5 * l_crit(=1.0e-6), l_crit(=1.0e-6))](https://github.com/jansetesen/IFC2SB/blob/master/src/Kernel_pre.cpp#L1231)  
    > analyze the products with some self checks and `BRepCheck_Analyzer`, which is a framework to check the overall validity of a shape. For a shape to be valid in Open CASCADE, it - or its component subshapes - must respect certain criteria. These criteria are checked by the function `IsValid`. `bool valid` is a member variable of Product, that we use to set a flag about the shape's validity. The reasons one may be invalid are as followed:  
    > 
    > * It references no underlying shape with the potential to be given a location and an orientation (IsNull).  
    > * Shape has a volume smaller than 1.0e-8.  
    > * There is no shell.  
    > * Face does not belong to a shell in product.  
    > * Shell is not closed.  
    > * Shell is not consistently oriented.  
    > * Shell normals pointing inwards.  
    > * Shell has bad edges(Open CASCADE literature).  
    > * Shell has free edges(Open CASCADE literature).  
    > * Face/Wire/Edge/Vertex is not valid according to the `IsValid()` function.  

    > If none of these come in, than `product.valid=true` will be set, otherwise it is false.  
* ### [K.fuse_products(products, l_crit(=1.0e-6))](https://github.com/jansetesen/IFC2SB/blob/master/src/Kernel.cpp#L3257)  
    > all the products that have the valid attribute as false, will have their product.shape "fused". With `BOPAlgo_Builder` a General Fuse algorithm will be performed. BOPAlgo_Builder is a base algorithm class for the algorithms in the Boolean Component. Its main purpose is to build the split parts of the argument shapes from which the result of the operations is combined. The result of the General Fuse algorithm itself is a compound containing all split parts of the arguments. And then all the faces from this result compound will be sewed with `BRepBuilderAPI_Sewing`. The result shape `TopoDS_Shape& SewedShape()` will be set as the `product.shape`.  
* ### [check_products(products, 5 * l_crit(=1.0e-6), l_crit(=1.0e-6))](https://github.com/jansetesen/IFC2SB/wiki/1\)-prepare_products(K,-opening_shapes)#check_productsproducts-5--l_crit10e-6-l_crit10e-6) 
    > same function again to make sure that the new shapes really are correct.
* ### [remove_products(products)](https://github.com/jansetesen/IFC2SB/blob/b4f0d386f283460f11b00d7bf0830174b984be9b/src/Kernel_pre.cpp#L1072C18-L1072C18)  
    > remove the products that are !product.valid from the products list. 
 
![fuse_products drawio (6)](https://github.com/jansetesen/IFC2SB/assets/140166578/0eb2da81-f4f0-4fe4-b3e8-fa3a59cf0b11)

* ### ifcspaces = [K.create_shapes_of_IfcSpaces(model, settings)](https://github.com/jansetesen/IFC2SB/blob/master/src/Kernel_pre.cpp#L1142)
    > filter a geom_iterator by `entity_filter.entity_names= "IfcSpace"`. An empty `list<ifcspaceInfo> old_spaces` will be initialized, where ifcspaceInfo is a struct with elements (IfcUtil::IfcBaseEntity geom_object->product(), string geom_object->guid(), TopoDS_Solid solid, Bnd_Box bnd = aabb(TopoDS_Shape of the geom_object, 0.01), double volume(TopoDS_Solid solid)). The objects in the IfcFile, as long as they meet the filter requirement (entity_names= "IfcSpace"), will be iterated and their TopoDsShapes will be generated. Then these shapes will be healed (ShapeHealing(TopoDS_Shape S).heal_shape() is a separate algorithm itself) and they will be pushed to old_spaces with their infos as above. At the end `old_spaces` will be returned to `list<ifcspaceInfo> ifcspaces`.  

*** 
Also at the end of `prepare_products(...)`, there is a `list<ifcspaceInfo> ifcspaces` that contains the original IfcSpaces from the input IfcFile, which will be later used in link_old_IfcSpace_data in process_model and the `list<Product> products` that contains the valid products. Both `products` and `ifcspaces` are private member variables of Graph.