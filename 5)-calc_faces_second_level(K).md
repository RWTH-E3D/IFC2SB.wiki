Boundaries second level. First project non boundary faces onto boundary faces and split them by clipping:

* ### find_clipping_pairs(M_planar, M_curved, faces_1st_level, faces_non_sb, max_transmission_length)  
    >   non SB faces clipping faces_1st_level, virtual faces are excluded. cfaceSetMap M_planar and cfaceSetMap M_curved are the faces with planar/linear faces or edges and faces with curved faces or edges. cfaceSetMap is a typedef of std::map<cFace *, std::set<cFace *>>. 

* ### find_clipping_pairs_2(M_planar, M_curved, faces_1st_level, max_transmission_length, double min_angle = 95 * M_PI / 180)  
    >   SB faces mutual clipping, virtual faces are excluded  

* ### K.clip_faces(faces_1st_level, faces_2nd_level, M_planar, M_curved, max_transmission_length, double fuzzy_tol = 1.0e-5, face_id_counter)  
    >  ![Clipping drawio](https://github.com/user-attachments/assets/1dfe2828-f972-474d-a1e0-2f3cc890c291)  

