COMPILING & INSTALLING
=====================

Dependencies
------------

+ autoconf, automake and libtool up to dated to a recent version.
+ C++ Boost library (>= 1.56), check [Boost download site] [boost].
+ GNUcompiler (>= 4.4)
+ Ruby interpreter (>= 2.2.0), check [Ruby version Manager] [rvm].


For single user installation for developers
-------------------------------------------

    $ mkdir -p local_eclipse/{tmp,sandbox}                 # Create a sandbox directories
    $ cd local_eclipse                                     # enter in the directory
    $ git clone git@github.com:DICL/Eclipse.git            # Clone the project from github
    $ sh autogen.sh                                        # Generate configure script 
    $ cd ../tmp                                            # Go to building folder
    $ sh ../Eclipse/configure --prefix=`pwd`/../sandbox    # Generate Makefile

    In case that boost library is in a non standard place

    $ sh ../Eclipse/configure --prefix=`pwd`/../sandbox --with-boost=/pathtoboostheaders  # Generate Makefile

    Lastly,

    ### This last command will be needed whenever you want to recompile the source
    $ make [-j#] install                                   # Compile & install add -j flag to speed up

Now edit in your **~/.bashrc** or **~/.profile**:

    export PATH="/home/*..PATH/To/eclipse/..*/sandbox/bin":$PATH
    export LIBRARY_PATH="/home/*..PATH/To/eclipse/..*/sandbox/lib"
    export C_INCLUDE_PATH="/home/*..PATH/To/eclipse/..*/sandbox/include"
    export MANPATH=`manpath`:/home*..PATH/To/eclipse/..*/sandbox/share/man

For the configuration refer to the manpage:

    $ man eclipsefs

or 

  [[Configuration]]

<!--links-->
[boost]: http://www.boost.org/users/history/version_1_58_0.html
[rvm]:   https://rvm.io/
