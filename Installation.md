DISCLAIMER: the installation procedure has only been tested with Ubuntu 20.04 and on the DUNE nodes (SLF 7.9 (Nitrogen))

# Dependencies
* [ROOT](https://root.cern/install/) v6_22_00 through v6_22_06
* [Python 3](https://www.python.org/download/releases/3.0/) (also a dependency of ROOT)
* [CMake](https://cmake.org/) v3.8 through v3.19

GArAna is designed to be lightweight and portable. It already exists as a UPS product, available from any of the DUNE gpvms. While GArAna is a dependency of GArSoft, it is free from the heavy art framework, so building proceeds much faster. 

# On any dunegpvm
This option is the easiest, but the user may experience slow performance with graphics depending on how your connection is configured. 

If you are not planning to do GArAna development and you only intend to analysis macros, you can simply set up the UPS product.
1. Setup the basics 
```
source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh
```
2. Check available releases 
```
ups list -aK+ garana
```
3. Note the latest version and set it up 
```
setup garana -v vXX_YY_ZZ -q compiler:prof-or-debug
```
4. Run your macros :)

If you want access to a file in the garana repository, e.g. a macro template, you can clone and build garana in your work area using mrb tools.
1. Setup the basics 
```
source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh
```
2. Make a directory to contain the project 
```
mkdir myworkdir
```
3. Make a new development area in that directory 
```
cd myworkdir
export MRB_PROJECT=garana
export MRB_QUALS=compiler (c7, e19 or e20) : prof or debug
mrb newDev -v vXX_YY_ZZ -q compiler (c7, e19 or e20) : prof or debug
source local*/setup 
```
4. Clone garana to source area
```
cd src
mrb g garana
```
5. Build and install garana
```
mrbsetenv
mrb i -j(number of cores)
```

# Locally (e.g. on your laptop)
This option is probably preferred for speed, especially with graphics.

1. In your installation area, clone the garana git repository  
```shell
git clone https://github.com/chilge/garana 
```
2. Make a directory to contain the build, garana_build for example
3. cd into the build directory
4. Generate the CMake files
``` cmake
cmake -DBUILD_W_CET=OFF /path/to/garana
```
5. Build
``` cmake
cmake --build . -j<number of cores>
```
6. Install (depending on the default install area on your system, this may require super user permissions)
``` cmake
cmake --install .
```
You should now have access to the garana libraries. You can verify this by checking for a path to one of the garana executibles
``` shell
which gar
```