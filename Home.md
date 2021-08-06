Welcome to the root_serialization wiki!

## Building code on Cori 

* git checkout feature/hdf5_writer

* make a separate build directory for out of source build and cd into it. 

* module load gcc/10.1.0

* module load cmake/3.20.2

* module load cray-hdf5/1.12.0.0

* We are now using root version built via spack native on Cori (by Patrick Gartung), here is the final cmake command with all the necessary cmake variables: 

` cmake ../root_serialization/ -Dzstd_DIR=/global/u1/g/gartung/spack/opt/spack/cray-cnl7-haswell/gcc-10.1.0/zstd-1.5.0-4mdd6ciw3hm5fqbpvipb5vxg3sbipvd4/lib64/cmake/zstd -DROOT_DIR=/global/u1/g/gartung/spack/opt/spack/cray-cnl7-haswell/gcc-10.1.0/root-6.24.02-hxlthr6nsw7kyndfjb5ef326tdjdya3k/cmake -DTBB_DIR=/global/u1/g/gartung/spack/opt/spack/cray-cnl7-haswell/gcc-10.1.0/intel-tbb-2020.3-u3gn6gesri6ytgpe6izjd2i4mvlnrtkx/cmake -DCMAKE_PREFIX_PATH=/global/u1/g/gartung/spack/opt/spack/cray-cnl7-haswell/gcc-10.1.0/lz4-1.9.3-gkvb5log7gbikp5bcn4fn5kjchic32g6 -Dnlohmann_json_DIR=/global/u1/g/gartung/spack/opt/spack/cray-cnl7-haswell/gcc-10.1.0/nlohmann-json-3.9.1-vomlzbroxofzwy65k66itu4atq4dqxh4/lib64/cmake/nlohmann_json -DCMAKE_CXX_COMPILER=/opt/gcc/10.1.0/bin/gcc -DHDF5_DIR=${HDF5_DIR} -DCMAKE_BUILD_TYPE=Debug
`

* make -j10

* ctest -j10 

## Running code on Cori

`export LD_LIBRARY_PATH=/opt/cray/job/2.2.4-7.0.1.1_3.50__g36b56f4.ari/lib64:/opt/intel/compilers_and_libraries_2019.3.199/linux/compiler/lib/intel64:/opt/intel/compilers_and_libraries_2019.3.199/linux/mkl/lib/intel64:/usr/common/software/darshan/3.2.1/lib:/global/u1/g/gartung/spack/opt/spack/cray-cnl7-haswell/gcc-10.1.0/fwdata-master-wcv3q3c5u7nglhqpw5pmrba3bxr55pjl/lib:/global/u1/g/gartung/spack/opt/spack/cray-cnl7-haswell/gcc-10.1.0/root-6.24.02-hxlthr6nsw7kyndfjb5ef326tdjdya3k/lib
`

`export ROOT_INCLUDE_PATH=:/global/u1/g/gartung/spack/opt/spack/cray-cnl7-haswell/gcc-10.1.0/fwdata-master-wcv3q3c5u7nglhqpw5pmrba3bxr55pjl/src:/global/u1/g/gartung/spack/opt/spack/cray-cnl7-haswell/gcc-10.1.0/fmt-8.0.1-5bptgwru6v4nse2f2wekkzklzqsrwjac/include:/global/u1/g/gartung/spack/opt/spack/cray-cnl7-haswell/gcc-10.1.0/root-6.24.02-hxlthr6nsw7kyndfjb5ef326tdjdya3k/include
`

`./threaded_io_test ReplicatedRootSource=/global/homes/s/ssehrish/cce-ios/250202_181_RECO.root 1 1 0 10`