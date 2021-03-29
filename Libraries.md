You do not need to download the following files.
The libraries will be automatically downloaded if needed when building the source "make yambo"

In case you are going to compile yambo on a machine that does not have access to the internet, you can first get all needed files in the proper place just entering the yambo source and running (option available since version 5.0)

`./sbin/download_all_libs.sh`

# Internal Libraries (Needed since yambo 5.0)

As part of the modularization of the Yambo code, one of the goals is to split the source into different blocks (or modules), and eventually promote them into libraries. So far we created, as an experimental library, the driver library.
The source code of the library is not contained anymore in the main repo of the yambo code, but it has been moved in a submodule

https://github.com/yambo-code/yambo-libraries

This is the latest release of the driver
* [driver-0.0.2.tar.gz](https://github.com/yambo-code/yambo-libraries/archive/0.0.2.tar.gz)


# External Libraries

Following a list of libraries that are part of the Yambo code distribution.

* [lapack-3.9.0.tar.gz](https://github.com/yambo-code/yambo/files/5815600/lapack-3.9.0.tar.gz)
* [netcdf-fortran-4.5.3.tar.gz](https://github.com/yambo-code/yambo/files/5815675/netcdf-fortran-4.5.3.tar.gz)
* [netcdf-c-4.7.4.tar.gz](https://github.com/yambo-code/yambo/files/4570415/netcdf-c-4.7.4.tar.gz)
* [pnetcdf-1.12.1.tar.gz](https://github.com/yambo-code/yambo/files/4570465/pnetcdf-1.12.1.tar.gz)
* [hdf5-1.12.0.tar.gz](https://github.com/yambo-code/yambo/files/4574415/hdf5-1.12.0.tar.gz)
* [scalapack-2.1.0.tar.gz](https://github.com/yambo-code/yambo/files/5068134/scalapack-2.1.0.tar.gz)
* [petsc-3.13.4.tar.gz](https://github.com/yambo-code/yambo/files/5069492/petsc-3.13.4.tar.gz)
* [slepc-3.13.3.tar.gz](https://github.com/yambo-code/yambo/files/5069493/slepc-3.13.3.tar.gz)
* [iotk-y1.2.2.tar.gz](https://github.com/yambo-code/yambo/files/962173/iotk-y1.2.2.tar.gz)
* [etsf_io-1.0.4.tar.gz](https://github.com/yambo-code/yambo/files/845218/etsf_io-1.0.4.tar.gz)
* [libxc-2.2.3.tar.gz](https://github.com/yambo-code/yambo/files/783150/libxc-2.2.3.tar.gz)
* [blacs.tar.gz](https://github.com/yambo-code/yambo/files/783152/blacs.tar.gz)
* [slatec.tar.gz](https://github.com/yambo-code/yambo/files/783247/slatec.tar.gz)
* [fftw-3.3.6-pl1.tar.gz](https://github.com/yambo-code/yambo/files/838458/fftw-3.3.6-pl1.tar.gz)
* [fftqe.tar.gz](https://github.com/yambo-code/yambo/files/844228/fftqe.tar.gz)
* [futile-1.0](https://github.com/yambo-code/yambo/files/3900885/futile-yambo.tar.gz)
* [yaml-0.2.2](https://github.com/yambo-code/yambo/files/3901837/yaml-0.2.2.tar.gz)

### Older versions / no more used
* [hdf5-1.8.18.tar.gz](https://github.com/yambo-code/yambo/files/838459/hdf5-1.8.18.tar.gz)
* [netcdf-4.4.1.1.tar.gz](https://github.com/yambo-code/yambo/files/855476/netcdf-4.4.1.1.tar.gz)
* [netcdf-fortran-4.4.4.tar.gz](https://github.com/yambo-code/yambo/files/855477/netcdf-fortran-4.4.4.tar.gz)
* [lapack-3.6.1.tar.gz](https://github.com/yambo-code/yambo/files/783151/lapack-3.6.1.tar.gz)
* [iotk-y1.2.1.tar.gz](https://github.com/yambo-code/yambo/files/783147/iotk-y1.2.1.tar.gz)
* [netcdf-y4.1.3_v2.tar.gz](https://github.com/yambo-code/yambo/files/783148/netcdf-y4.1.3_v2.tar.gz)
* [libxc-y2.0.3.tar.gz](https://github.com/yambo-code/yambo/files/2427464/libxc-y2.0.3.tar.gz)
* [scalapack-2.0.2.tar.gz](https://github.com/yambo-code/yambo/files/783153/scalapack-2.0.2.tar.gz)
* [petsc-3.7.4.tar.gz](https://github.com/yambo-code/yambo/files/783154/petsc-3.7.4.tar.gz)
* [slepc-3.7.3.tar.gz](https://github.com/yambo-code/yambo/files/789647/slepc-3.7.3.tar.gz)

