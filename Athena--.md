
# Downloading the code

To download the code using the standard command line Git, type:
```
$ git clone https://github.com/PrincetonUniversity/athena
```

The latest release is 24.0 and is distribuited on [the GitHub repository](https://github.com/PrincetonUniversity/athena). You can download the code from the repository using any Git client. See the [GitHub Release Notes](https://github.com/PrincetonUniversity/athena/releases) for more details on what has changed.

If you would like to check out the v24.0 tag, please use the following commands :
```
$ cd athena
$ git checkout v24.0
```

# Configuring and compiling
Before compiling codes, please load modules you would like to use. The following example is using intel compiler, openmpi, hdf5 and fftw3 environment:
```
$ module add intel/2020u4 openmpi/4.1.1 hdf5/1.12.1 fftw/3.3.10
```

Athena++ is compiled from an automatically generated Makefile. From the top-level directory, the code can be configured as follows:
```
$ $ python3 configure.py --prob blast --coord cartesian --eos isothermal --flux default -hdf5 -h5double --hdf5_path=$HDF5_DIR --cxx icpc -mpi --mpiccmd mpicxx -fft -omp --cflag='-march=core-avx2'
  Your Athena++ distribution has now been configured with the following options:
  Problem generator:            blast
  Coordinate system:            cartesian
  Equation of state:            isothermal
  Riemann solver:               hlle
  Magnetic fields:              OFF
  Number of scalars:            0
  Number of chemical species:   0
  Special relativity:           OFF
  General relativity:           OFF
  Radiative Transfer:           OFF
  Implicit Radiation:           OFF
  Cosmic Ray Transport:         OFF
  Cosmic Ray Diffusion:         OFF
  Frame transformations:        OFF
  Self-Gravity:                 OFF
  Super-Time-Stepping:          OFF
  Chemistry:                    OFF
  KIDA rates:                   OFF
  ChemRadiation:                OFF
  chem_ode_solver:              OFF
  Debug flags:                  OFF
  Code coverage flags:          OFF
  Linker flags:                  -L/software/opt/hdf5/1.12.1/openmpi/4.1.1/intel/2020u4/lib  -lfftw3_omp -lfftw3 -lhdf5
  Floating-point precision:     double
  Number of ghost cells:        2
  MPI parallelism:              ON
  OpenMP parallelism:           ON
  FFT:                          ON
  HDF5 output:                  ON
  HDF5 precision:               double
  Compiler:                     icpc
  Compilation command:          mpicxx  -I/software/opt/hdf5/1.12.1/openmpi/4.1.1/intel/2020u4/include -O3 -std=c++11 -ipo -xhost -inline-forceinline -qopenmp-simd -qopt-prefetch=4 -qoverride-limits -diag-disable=10441 -qopenmp -march=core-avx2
```

It's better to remove '-xhost' compiler option, sinice kawas is installed AMD CPU. So, you could edit the 'Makefile' file directlly or modify the 'configure.py' python script. If you will make the athena binaray file for many times, you could modifiy the 'configure.py' file. otherwise, you could edit the 'Makefile' file.
```
$ sed -i 's/-xhost //' Makefile
or
$ sed -i 's/-xhost //' configure.py
```

If you only modify the 'configure.py', you need to rerun the previous "python3 configure.py" command. After you modify the Makefile file, you could start to compile the athena binaray.
```
$ make clean
$ make
```
