
The program starts in [main](https://github.com/jansetesen/IFC2SB/blob/b4f0d386f283460f11b00d7bf0830174b984be9b/src/main.cpp#L53) with the arguments that are written to the command line. If we have graph as an argument, then a Graph object will be initialized and run. If we have clip as an argument, a Clip object will be initialized and run. But not both graph and clip. 

Let's say we have graph as an argument. Then an object `G` of the type Graph is initialized, taking these arguments as member variables such as input file, output file, number of threads, max transmission length, etc. 
And with [G.run()](https://github.com/jansetesen/IFC2SB/blob/b4f0d386f283460f11b00d7bf0830174b984be9b/src/main.cpp#L254C26-L254C26) it starts the space boundary generation.

## [Graph::run()](https://github.com/jansetesen/IFC2SB/blob/b4f0d386f283460f11b00d7bf0830174b984be9b/src/Graph.cpp#L108)  
A Kernel object `Kernel K(num_threads)` and an empty `unordered_map<IfcUtil::IfcBaseClass*, TopoDs_Shape> opening_shapes` are initialized. After that, Graph member functions will be called in order. ([prepare_products(K, opening_shapes)](https://github.com/jansetesen/IFC2SB/blob/b4f0d386f283460f11b00d7bf0830174b984be9b/src/Graph.cpp#L149), [process_faces(K, opening_shapes)](https://github.com/jansetesen/IFC2SB/blob/b4f0d386f283460f11b00d7bf0830174b984be9b/src/Graph.cpp#L304), [calc_faces_first_level(K)](https://github.com/jansetesen/IFC2SB/blob/b4f0d386f283460f11b00d7bf0830174b984be9b/src/Graph.cpp#L371C4-L371C4), [calc_faces_first_level_normals_known(K)](https://github.com/jansetesen/IFC2SB/blob/b4f0d386f283460f11b00d7bf0830174b984be9b/src/Graph.cpp#L442C35-L442C49), [calc_faces_first_level_normals_unknown(K)](https://github.com/jansetesen/IFC2SB/blob/b4f0d386f283460f11b00d7bf0830174b984be9b/src/Graph.cpp#L572C35-L572C35) [process_spaces(K)](https://github.com/jansetesen/IFC2SB/blob/b4f0d386f283460f11b00d7bf0830174b984be9b/src/Graph.cpp#L663), [calc_faces_second_level(K)](https://github.com/jansetesen/IFC2SB/blob/b4f0d386f283460f11b00d7bf0830174b984be9b/src/Graph.cpp#L799), [process_model(K)](https://github.com/jansetesen/IFC2SB/blob/b4f0d386f283460f11b00d7bf0830174b984be9b/src/Graph.cpp#L926C22-L926C22)) Almost every function that is called inside these functions are member functions of Kernel.  

The include_entities describe which Ifc entites should be taken into consideration for space boundary generation. Some global variables such as fuzzy tolarence, offset length and which entities are going to be offsetted (offset_entities) are also defined in the code. These can be changed inside the code from Graph.cpp or Clip.cpp. 
![image](https://github.com/user-attachments/assets/6fb0c427-7b2b-4c69-a761-99b8ef79c619)  

![image](https://github.com/user-attachments/assets/403aea00-782c-4743-9ff8-80f06c58b257)  

The default values of threads or maximal transmission length can be modified inside main.cpp, even though the wanted values can be entered through the command line.
