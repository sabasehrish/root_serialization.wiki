Welcome to the root_serialization wiki!

## Building code on Perlmutter

* git clone -b feature/mpi https://github.com/sabasehrish/root_serialization

* make a separate build directory for out of source build and cd into it. 

* source ~gartung/spack/share/spack/setup-env.sh

* spack env activate root-serialization-framework

* module load cmake

* module load cray-hdf5-parallel

* module swap PrgEnv-intel PrgEnv-gnu

* We are now using root version built via spack native on Perlmutter (by Patrick Gartung), here is the final cmake command with all the necessary cmake variables: 

```
cmake ../root_serialization/ -DROOT_DIR=/pscratch/sd/g/gartung/spack/opt/spack/linux-sles15-zen3/gcc-12.3.0/root-master-bexdmk4ecpd2mr7zw4x4qfkbunek6qii/share/root/cmake -DTBB_DIR=/pscratch/sd/g/gartung/spack/opt/spack/linux-sles15-zen3/gcc-12.3.0/intel-tbb-2021.12.0-ihte5gi5hwz53qrhguebuvab4gkkbcbe/lib64/cmake/TBB -DCMAKE_PREFIX_PATH="/pscratch/sd/g/gartung/spack/opt/spack/linux-sles15-zen3/gcc-12.3.0/lz4-1.9.4-l7inctx6yea2r567lzatoor6xm2eokcn;/pscratch/sd/g/gartung/spack/opt/spack/linux-sles15-zen3/gcc-12.3.0/zstd-1.5.6-66xfyxxist3levso4wpba3w4pzl3jh2n" -Dnlohmann_json_DIR=/pscratch/sd/g/gartung/spack/opt/spack/linux-sles15-zen3/gcc-12.3.0/nlohmann-json-3.11.3-iu2vkbctfdnltmrnsmcehrby7mhzmrfb/lib64/cmake/nlohmann_json  -DCMAKE_CXX_COMPILER=CC -DCMAKE_C_COMPILER=cc -DHDF5_DIR=$HDF5_DIR -DMPI_DIR=$CRAY_MPICH_DIR -DCMAKE_BUILD_TYPE=Debug
```

* make -j10

* Run tests: `ctest -j10` 


## Running code on Perlmutter

```
export ROOT_INCLUDE_PATH=/pscratch/sd/g/gartung/external/src/cms_miniaod_dict:/pscratch/sd/g/gartung/external/install/clhep/include:/pscratch/sd/g/gartung/external/install/hepmc/include:/pscratch/sd/g/gartung/external/install/HepMC3/include:/pscratch/sd/g/gartung/external/install/oneTBB/include:/pscratch/sd/g/gartung/external/install/fmt/include:/pscratch/sd/g/gartung/spack/opt/spack/linux-sles15-zen3/gcc-12.3.0/root-master-bexdmk4ecpd2mr7zw4x4qfkbunek6qii/include/root:$ROOT_INCLUDE_PATH
```
```
export LD_LIBRARY_PATH=/pscratch/sd/g/gartung/external/build/cms_miniaod_dict/lib:/pscratch/sd/g/gartung/spack/opt/spack/linux-sles15-zen3/gcc-12.3.0/root-master-bexdmk4ecpd2mr7zw4x4qfkbunek6qii/lib/root:/global/u1/g/gartung/pscratch/cce-ios/build:$LD_LIBRARY_PATH
```

`./threaded_io_test ReplicatedRootSource=/global/homes/s/ssehrish/cce-ios/250202_181_RECO.root 1 1 0 10 HDFOutputer=reco.h5`

`./threaded_io_test HDFSource=reco.h5 1 1 0 10 HDFOutputer=reco2.h5`

`./threaded_io_test HDFSource=reco.h5 1 1 0 10 PDSOutputer=reco.pds`

For running with parallel HDF5 module, there are two modules available that differs on event distribution; PHDFBatchEventsOutputer and PHDFBatchEventsV2Outputer
`srun -n 4 ./mpi/mpi_threaded_io_test --mode=2 --source=RepeatingRootSource --ilist=input.txt --jt=64 --scale=0. --je=1 --nevents=1280 --useIMT=false --outputtype=PHDFBatchEventsOutputer --olist=output.txt`