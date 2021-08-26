Welcome to the root_serialization wiki!

## Building code on Cori 

* git checkout feature/hdf5_writer

* make a separate build directory for out of source build and cd into it. 

* module load gcc/10.1.0

* module load cmake/3.20.2

* module load cray-hdf5/1.12.0.0

* module swap PrgEnv-intel/6.0.5 PrgEnv-gnu/6.0.9 

* We are now using root version built via spack native on Cori (by Patrick Gartung), here is the final cmake command with all the necessary cmake variables: 

`export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/global/u1/g/gartung/spack/opt/spack/cray-cnl7-haswell/gcc-10.1.0/fwdata-master-wcv3q3c5u7nglhqpw5pmrba3bxr55pjl/lib:/global/u1/g/gartung/spack/opt/spack/cray-cnl7-haswell/gcc-10.1.0/root-6.24.02-hxlthr6nsw7kyndfjb5ef326tdjdya3k/lib
`

`export ROOT_INCLUDE_PATH=/global/u1/g/gartung/spack/opt/spack/cray-cnl7-haswell/gcc-10.1.0/fwdata-master-wcv3q3c5u7nglhqpw5pmrba3bxr55pjl/src:/global/u1/g/gartung/spack/opt/spack/cray-cnl7-haswell/gcc-10.1.0/fmt-8.0.1-5bptgwru6v4nse2f2wekkzklzqsrwjac/include:/global/u1/g/gartung/spack/opt/spack/cray-cnl7-haswell/gcc-10.1.0/root-6.24.02-hxlthr6nsw7kyndfjb5ef326tdjdya3k/include
`

` cmake ../root_serialization/ '-DCMAKE_PREFIX_PATH=/global/u1/g/gartung/spack/opt/spack/cray-cnl7-haswell/gcc-10.1.0/zstd-1.5.0-4mdd6ciw3hm5fqbpvipb5vxg3sbipvd4;/global/u1/g/gartung/spack/opt/spack/cray-cnl7-haswell/gcc-10.1.0/intel-tbb-2020.3-u3gn6gesri6ytgpe6izjd2i4mvlnrtkx/;/global/u1/g/gartung/spack/opt/spack/cray-cnl7-haswell/gcc-10.1.0/root-6.24.02-hxlthr6nsw7kyndfjb5ef326tdjdya3k/;/global/u1/g/gartung/spack/opt/spack/cray-cnl7-haswell/gcc-10.1.0/lz4-1.9.3-gkvb5log7gbikp5bcn4fn5kjchic32g6;/global/u1/g/gartung/spack/opt/spack/cray-cnl7-haswell/gcc-10.1.0/nlohmann-json-3.9.1-vomlzbroxofzwy65k66itu4atq4dqxh4/' -DCMAKE_CXX_COMPILER=/opt/gcc/10.1.0/bin/gcc -DHDF5_DIR=${HDF5_DIR} -DCMAKE_BUILD_TYPE=Debug
`

* make -j10

* Run tests: `ctest -j10` 

## Running code on Cori

`./threaded_io_test ReplicatedRootSource=/global/homes/s/ssehrish/cce-ios/250202_181_RECO.root 1 1 0 10 HDFOutputer=reco.h5`

`./threaded_io_test HDFSource=reco.h5 1 1 0 10 HDFOutputer=reco2.h5`

`./threaded_io_test HDFSource=reco.h5 1 1 0 10 PDSOutputer=reco.pds`