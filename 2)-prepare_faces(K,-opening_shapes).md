 
> original faces 
* ### K.collect_original_faces(products, ifc_faces)  
    > list<oFace> ifc_faces is a private member variable of Graph and at the moment empty. For every product in products, TopExp_Explorer searches for TopAbs_SHELL in the TopoDsShape of the product. 


***
At the end of prepare_faces(...), there is a list<oFace> ifc_faces which contains the original faces, also the faces coming from IFC file or derived from them by offsetting.