This package has been tested on various architectures using compilers from IBM, Intel, GNU, and NVIDIA. To compile the code, follow these steps:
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
make sigma MACH=gfortran
```