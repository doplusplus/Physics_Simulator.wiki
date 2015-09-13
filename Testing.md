Tests are performed at each steps of the development to ensure that each the different modules are reliable and perform as intended. Individual tests are created for each units and are run each time the code is changed in this same module or sub-modules.

- First module to test: Sim module:  
  * Group 1: GeoTest for Geo.h  
      - Tests for the class Point:  
         + nullity test checks if the procedure "nullify" sets each coordinate to zero.
         + all 3 "CreatePoint_nx_ny_nz" procedures check the constructor with argument creates points with the expected coordinates.
         + PlaceTest checks that the "place" procedure sets each coordinate as specified.  
         + The AdditionTest checks the + operator behaviour.
