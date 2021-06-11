DISCLAIMER: the installation procedure has only been tested with Ubuntu 20.04 and on the DUNE nodes (SLF 7.9 (Nitrogen))

# Dependencies
* [ROOT](https://root.cern/install/) v6.22/00 and higher with pyROOT enabled (see local build install)
* [Python 3](https://www.python.org/download/releases/3.0/) (also a dependency of ROOT)
* [CMake](https://cmake.org/) v3.8 through v3.19

GArAna is designed to be lightweight and portable. It already exists as a UPS product, available from any of the DUNE gpvms. While GArAna is a dependency of GArSoft, it is free from the heavy art framework, so building proceeds much faster. 

# On any dunegpvm
This option is the easiest, but the user may experience slow performance with graphics depending on how your connection is configured. 

If you are not planning to do GArAna development and you only intend to analysis macros, you can simply set up the UPS product.
1. Setup the basics 
```shell
source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh
```
2. Check available releases 
```shell
ups list -aK+ garana
```
3. Note the latest version and set it up 
```shell
setup garana -v v00_00_13 -q e20:prof # may need to update version (vXX_YY_ZZ) and/or "flavor" (c7, e19 or e20) : (prof or debug)
```

If you want access to a file in the garana repository, e.g. a macro template, you can clone and build garana in your work area using mrb tools.
1. Setup the basics 
```shell
source /cvmfs/dune.opensciencegrid.org/products/dune/setup_dune.sh
```
2. Make a directory to contain the project 
```
mkdir myworkdir
```
3. Make a new development area in that directory 
```shell
cd myworkdir
export MRB_PROJECT=garana
export MRB_QUALS=e20:prof  # "flavor" (c7, e19 or e20) : (prof or debug)
mrb newDev -v v00_00_13 -q e20:prof # may need to update version (vXX_YY_ZZ) or change qualifiers
source local*/setup 
```
4. Clone garana to source area
```shell
cd $MRB_SOURCE
mrb g garana
```
5. Build and install garana
```shell
mrbsetenv
mrb i -j4 #(-j<number of cores>)
```

# Locally (e.g. on your laptop)
This option is probably preferred for speed, especially with graphics.

Note, to my knowledge, there are not any pre-compiled ROOT binaries with pyROOT support. If this was how you installed ROOT locally or otherwise do not currently have pyROOT support or are installing ROOT from scratch, you will need to (re)build ROOT with two build options specified at generation time: `-Dpython=ON -Dpython3=ON`. 

1. Make a work area and clone the garana git repository  
```shell
mkdir garana_work
cd garana_work
git clone https://github.com/chilge/garana # creates a new source directory called "garana"
```
2. Make a directory to contain the build and go there
```shell
mkdir garana_build
cd garana_build
```
3. Generate the CMake files
``` cmake
cmake -DBUILD_W_CET=OFF ../garana
```
4. Build it
``` cmake
cmake --build . -j4 # -j<number of cores>
```
5. Install (depending on the default install area on your system, this may require super user permissions)
``` cmake
cmake --install .
```
You should now have access to the garana libraries. You can verify this by checking for a path to one of the garana executibles
``` shell
which gar
```