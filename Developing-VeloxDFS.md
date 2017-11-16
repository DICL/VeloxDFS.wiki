<!-- 
vim: ft=markdown 
@page Developing Velox
-->
# HOW-TO add a new class

 1. Create the header file `.hh` and the definition file `.cc` for the class inside the `src/` directory.
 2. Create the unit test file `yourclass_test.cc` using `unittest++` API inside the test folder.
 3. Add both of the `.cc` files to the `units_SOURCES` variable inside `tests/Makefile.am`.
 4. Go to the the building folder and run.

    
     `$ sh ../VeloxDFS/configure --prefix ~/sandbox`

     `$ make -j8 check`

 5. Repeat step 4 until you debug all your errors.

