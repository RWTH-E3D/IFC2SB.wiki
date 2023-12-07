
The program starts in [main](https://github.com/jansetesen/IFC2SB/blob/b4f0d386f283460f11b00d7bf0830174b984be9b/src/main.cpp#L53) with the arguments that are written to the command line. If we have graph as an argument, then a Graph object will be initialized and run. If we have clip as an argument, a Clip object will be initialized and run. But not both graph and clip. 

Let's say we have graph as an argument. Then an object `G` of the type Graph is initialized, taking these arguments as member variables such as input file, output file, number of threads, max transmission length, etc. 
And with [G.run()](https://github.com/jansetesen/IFC2SB/blob/b4f0d386f283460f11b00d7bf0830174b984be9b/src/main.cpp#L254C26-L254C26) it starts the space boundary generation.

## [Graph::run()](https://github.com/jansetesen/IFC2SB/blob/b4f0d386f283460f11b00d7bf0830174b984be9b/src/Graph.cpp#L108)  
A Kernel object `Kernel K(num_threads)` and an empty `unordered_map<IfcUtil::IfcBaseClass*, TopoDs_Shape> opening_shapes` are initialized. After that, Graph member functions will be called in order. ([prepare_products(K, opening_shapes)](https://github.com/jansetesen/IFC2SB/wiki/1)-prepare_products(K,-opening_shapes)), [process_faces(K, opening_shapes)](https://github.com/jansetesen/IFC2SB/wiki/2)-prepare_faces(K,-opening_shapes)), [calc_faces_first_level(K)](https://github.com/jansetesen/IFC2SB/wiki/3)-calc_faces_first_level(K)), `process_spaces(K)`, `calc_faces_second_level(K)`, `process_model(K)`) Almost every function that is called inside these functions are member functions of Kernel. 
