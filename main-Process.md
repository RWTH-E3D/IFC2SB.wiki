# main.cpp

The program starts with the arguments that are written to the command line. If we have graph as an argument, then there will be a Graph object initialized and run. If we have clip as an argument, there will be a Clip object initialized and run. But not both graph and clip. 

Let's say we have graph as an argument. Then an object `G` of the type Graph is initialized, taking these arguments as member variables such as input file, output file, number of thread, max transmission length etc. 
And with `G.run()` it starts the space boundary generation.

## Graph::run()
A Kernel object `Kernel K(num_threads)` and an empty `unordered_map<IfcUtil::IfcBaseClass*, TopoDs_Shape> opening_shapes` are initialized. After that, Graph member functions will be called in order. (`prepare_products(K, opening_shapes)`, `process_faces(K, opening_shapes)`, `calc_faces_first_level(K)`, `process_spaces(K)`, `calc_faces_second_level(K)`, `process_model(K)`) Almost every function that is called inside these functions are member functions of Kernel. 
