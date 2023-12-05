# main.cpp  

The program starts with the arguments that are written to the command line. If we have graph as an argument, then there will be a Graph object initialized and run. If we have clip as an argument, there will be a Clip object initialized and run. But not both graph and clip. 

Let's say we have graph as an argument. Then an object `G` of the type Graph is initialized, taking these arguments as member variables such as input file, output file, number of thread, max transmission length etc. 
And with `G.run()` it starts the space boundary generation.

## Graph::run()  
A Kernel object `Kernel K(num_threads)` and an empty `unordered_map<IfcUtil::IfcBaseClass*, TopoDs_Shape> opening_shapes` are initialized. After that, Graph member functions will be called in order. (`prepare_products(K, opening_shapes)`, `process_faces(K, opening_shapes)`, `calc_faces_first_level(K)`, `process_spaces(K)`, `calc_faces_second_level(K)`, `process_model(K)`) Almost every function that is called inside these functions are member functions of Kernel. 

* ## prepare_products(K, opening_shapes)  
opening_shapes is empty right now, it has to do with integrate_openings_into_walls.
    * ### K.read_ifc_file(input, model)  
        > model is a IfcFile unique pointer. The input file from graph is moved/parsed to model.  
    * ### K.check_ifc_schema(model)  
        > identify ifc schema of model with a member function of IfcFile and store it in kernel. Such as `ifcSchema=IFC4x2`.  
    * ### K.get_length_conversion_factor(model)  
        > according to its ifc schema, calculates the right conversion factor from metre to <prefix>-metre and the number of digits to round double for ifc write by searching through the model(IfcFile) for the entities that match the positional argument "IfcSIUnit". IFC2SB tool calculates everything in metres. The standard precision of OCC is 1e-6m or 1e-3mm. Also if the ifc unit is mm, 1e-3 and 3 digits should be used. And if the ifc unit is m, 1e-6 and 6 digits should be used. (Or for km, 1e+3 and 9 digits.)  
    * ### K.geom_context_info(model)  
        > find the entities that match the positional argument "IfcGeometricRepresentationContext" in the ifc file that model points to by searching through the file with function model->instances_by_type. And print their ID's and infos to the command line.  
    * ### K.find_relevant_products(model, include_entities, non_void_filling_products, ...(bools)...)  
        > non_void_filling_products is an empty string set in the scope of prepare_products funtion for products, that are not void filling products (e.g. walls) and the other arguments are private member variables of Graph. according to its ifc schema, find all the elements of include_entities in the input ifc file by searching through it with function model->instances_by_type and create an IfcEntityList from these elements. IfcEntityList is a class in IfcOpenShell. include_entities are the Ifc classes to be included in the processing, that are already set in the program. Such as IfcWall, IfcSlab, IfcWindow, IfcDoor... And from that IfcEntityList, elements that are non-void-filling (e.g. walls) are found and their Global IDs are saved to the non_void_filling_products set.  
    * ### K.generate_shapes_from_ifc_guids(model, settings, products, non_void_filling_products, ...)  
        > all the arguments except non_void_filling_products are private member variables of Graph. geom_iterator is an iterator that iterates on the input ifc file. This geom_iterator is filtered with the Global IDs of non_void_filling_products. By going in order, TopoDs_Shapes of these geometrical objects are generated and these objects are loaded to the `list<Product> products` by products.emplace_back(geom_object->product(), geom_object->guid(), TopoDs_Shape). `list<Product> products` is a private member variable of Graph, that includes Product class instances containing e.g. geometry of IFC products.