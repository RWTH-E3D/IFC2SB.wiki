# main.cpp

The program starts with the arguments that are written to the command line. If we have graph as an argument, then there will be a Graph object initialized and run. If we have clip as an argument, there will be a Clip object initialized and run. But not both graph and clip. 

Let's say we have graph as an argument. Then an object `G` of the type Graph is initialized, taking takes these arguments as member variables.
and with `G.run()` it starts the space boundary generation.