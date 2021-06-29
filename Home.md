Welcome to the root_serialization wiki!

## Building code on Cori

* git checkout feature/hdf5_writer

* module load cmake/3.20.2

* make a separate build directory for out of source build and cd into it. 

* module load gcc/9.3.0

* cmake ../root_serialization -DROOT_DIR=/cvmfs/larsoft.opensciencegrid.org/products/root/v6_22_06a/Linux64bit+3.10-2.17-e20-p383b-prof/cmake



## Building and running code on Cori
This is work in progress, and instructions may evolve over time. 

### Getting code
Create a new top-level working directory

* `mkdir cce-ios`

* `cd cce-ios`

Get the mini-framework code, currently HDF5 writing is in a feature branch `feature/hdf5_writer`

* `git clone https://github.com/Dr15Jones/root_serialization.git`

* `cd root_serialization`

* `git checkout feature/hdf5_writer`

We are using HighFive header-only C++ library for HDF5 API, get the code in the top level cce-ios directory.

* `git clone https://github.com/BlueBrain/HighFive.git`

Since we are using CMS files in our testing, we need to set up CMS environment. We are using `gcc 8.2`, so need to make sure that CMS environment that we setup is using the same version of gcc. In the top-level directory, run the following two commands

* `export SCRAM_ARCH=slc7_amd64_gcc820` (may not be needed eventually)

* `scram project CMSSW_11_2_0_pre6`


At the stage, the cce-ios directory will have the following three directories: 

` CMSSW_11_2_0_pre6  HighFive root_serialization`

### Setting up environment, this is needed every time in a new shell. 

We need to load few modules that are needed. 

* `module swap PrgEnv-intel/6.0.5 PrgEnv-cray/6.0.9`

* `module load cray-hdf5/1.12.0.0` 

* `module load cmake/3.14.4`

Setting up cms environment as follows, assuming you are in a directory named cce-ios:

* `source /cvmfs/cms.cern.ch/cmsset_default.sh`

* `cd CMSSW_11_2_0_pre6/`

* `cmsenv`

Set up environment variables, these are for HDFoutputer, eventually we will update the CMakeLists to make this easier. 

* `export HIGHFIVE_INC=/global/homes/s/ssehrish/cce-ios/HighFive/include`

* `export HDF5_LIB=$HDF5_DIR/lib`

* `export HDF5_INC=$HDF5_DIR/include`

Now in the cce-ios directory, create a build directory and follow the steps:

* `mkdir build`

* `cd build`

* `cmake ../root_serialization/ -DHIGHFIVE_INC=$HIGHFIVE_INC -DROOT_DIR=$ROOTSYS/cmake -Dzstd_DIR=/cvmfs/cms.cern.ch/slc7_amd64_gcc820/external/zstd/1.4.5/lib/cmake/zstd`

* `make `

* `ctest` to run tests

For writing an HDF5 output file, look at the ReadMe for details on each option. 

* `./threaded_io_test RepeatingRootSource=/global/homes/s/ssehrish/cce-ios/250202_181_RECO.root 1 1 -1 10 HDFOutputer=/global/cscratch1/sd/ssehrish/outtest.h5`

Or for writing a root output file
* `./threaded_io_test RepeatingRootSource=/global/homes/s/ssehrish/cce-ios/250202_181_RECO.root 1 1 -1 10 RootOutputer=/global/cscratch1/sd/ssehrish/outtest.root`

For reading an HDF5 input file and writing either a root file or an HDF5 file

* `./threaded_io_test HDFSource=test.h5 1 1 -1 10 HDFOutputer=outtest.h5`

* `./threaded_io_test HDFSource=test.h5 1 1 -1 10 RootOutputer=outtest.root`

