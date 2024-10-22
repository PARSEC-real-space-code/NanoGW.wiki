This package has been tested on various architectures using Intel, NVIDIA, GNU, or IBM compilers. To compile the code, follow these steps:
* Review the machine-dependent parameter files in the [config](https://github.com/PARSEC-real-space-code/NanoGW/tree/main/config) directory. Choose the one that matches your system and modify it if necessary, or create a new file for your configuration. The default extensions of executable files are typically `.mpi` (for parallel versions with MPI) or `.ser` (for serial versions without MPI).

* Compile the extra libraries in [LIB](https://github.com/PARSEC-real-space-code/NanoGW/tree/main/LIB) before building the main NanoGW code:
```bash
cd LIB/libstring_f
./configure --prefix=$(pwd)
make
make install

cd ../libxc
./configure --prefix=$(pwd)
make
make install
cd ../..
```

* Use `make` to see available compiling options. Set the `MACH` parameter either in [Makefile](https://github.com/PARSEC-real-space-code/NanoGW/blob/main/Makefile) or when running the `make` command, for example:
```bash
make sigma MACH=ubuntu_intel
```

## Dependencies with external libraries
### Message passing
NanoGW uses MPI to enable parallel computation and is compliant with the old MPI-1 standard. In your `make.*.h` file, make sure that the `-DMPI` flag is added.

### Linear algebra
NanoGW relies on BLAS and LAPACK for dense matrix operations. If necessary, specify the location of these libraries in your `make.*.h` file.

### Distributed linear algebra
Parallel diagonalization of dense matrices is supported if ScaLAPACK is available. If necessary, define the location of these libraries in your `make.*.h` file. If you prefer to use MPI without ScaLAPACK, add `-DNOSCALA` to the list of macros.

### Fast Fourier transform (FFT)
This package makes extensive use of FFTs, even if the electronic system is confined. FFTs are done by external libraries, so you need one of the following:
* FFTW 3: the most widely used open-source FFT library. Add the macro `-DUSEFFTW3`.
* FFTW 2: an older version of FFTW. Add the macro `-DUSEFFTW2`. This is not recommended.
* Intel MKL: a library of optimized math routines distributed by Intel. You may add the macro `-DUSEMKL`. Note that new versions of MKL provide an FFTW3 interface, so you still can use `-DUSEFFTW3`, which is recommended. Try to compile the `mkl_dfti` module into the `tmp_*` directory if you meet an error of it missing when compiling:
```bash
ifx -c /opt/intel/oneapi/mkl/latest/include/mkl_dfti.f90
```
* ESSL (Engineering Scientific Subroutine Library): a proprietary math library from IBM. Add the macro `-DUSEESSL`.

### Exchange-correlation functional
Tools to calculate exchange-correlation functionals are an essential part of DFT codes. NanoGW uses an obsolete version of the LIBXC library developed by [the OCTOPUS team](https://www.octopus-code.org). A copy of these codes can be found in the [LIB](https://github.com/PARSEC-real-space-code/NanoGW/tree/main/LIB) directory. You also need to define the location of the libraries in your `make.*.h` file.

### GPU support
The new version of NanoGW supports GPU offloading when using the Lanczos method in the SIGMA calculation. To take advantage of this feature, ensure that your system has the appropriate GPU drivers and libraries installed. The current version supports several GPU configurations. If you use NVIDIA GPUs and CUDA libraries, add `-D_CUDA` in your `make.*.h` file.

## Porting issues
As long as you use a reliable Fortran compiler and the environment is properly defined, porting the code to new machines should be painless. There are no major machine-dependent functions in the source code. However, if you use GNU Fortran, you may encounter issues with the BLAS dot product functions. In such cases, specify the auxiliary source file `AUX_SRC = aux_gfortran.f90` in your `make.*.h` file. Otherwise, use `AUX_SRC = aux_generic.f90`. These wrapper files can be found in the [shared](https://github.com/PARSEC-real-space-code/NanoGW/tree/main/shared) directory.