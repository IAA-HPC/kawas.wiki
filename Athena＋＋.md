
##### Table of Contents  
- [Downloading the code](#downloading-the-code)
- [Configuring and compiling](#configuring-and-compiling)
- [Running](#running)
- [Plotting](#plotting)
- [Optimization using OpenMP](#optimization-using-openmp)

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
Before compiling codes, please load environment modules you would like to use. The following example is using intel compiler, openmpi, hdf5 and fftw3 environment modules:
```
$ module add intel/2020u4 openmpi/4.1.1 hdf5/1.12.1 fftw/3.3.10
```

Athena++ is compiled from an automatically generated Makefile. From the top-level directory, the code can be configured as follows:
```
$ python3 configure.py --prob blast -b -hdf5 -h5double --hdf5_path=$HDF5_DIR --cxx icpc -mpi --mpiccmd mpicxx -fft -omp --cflag='-march=core-avx2'
  Your Athena++ distribution has now been configured with the following options:
  Problem generator:            blast
  Coordinate system:            cartesian
  Equation of state:            adiabatic
  Riemann solver:               hlld
  Magnetic fields:              ON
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

It's better to replace the '-xhost' compiler option to the '-march=core-avx2', sinice [kawas](https://hpc.tiara.sinica.edu.tw/facilities/kawas/) is installed AMD CPU. So, you could edit the 'Makefile' file directlly or modify the 'configure.py' python script. If you will make the athena binaray file for many times, you could modifiy the 'configure.py' file. otherwise, you could just edit the 'Makefile' file.
```
$ sed -i 's/-xhost //' Makefile
or
$ sed -i 's/-xhost //' configure.py
```

If you only modify the 'configure.py', you need to execute the previous "python3 configure.py" command to regenerate the 'Makefile'. After you modify or generate the 'Makefile', you could start to compile the athena binaray.
```
$ make clean
$ make
```
This places the executable athena in the bin/ directory. Available configuration options are covered in [Configuring](https://github.com/PrincetonUniversity/athena/wiki/Configuring).

# Running
Once you have the athena binaray built, you are ready to run the simulation. Just copy the example initial condition file from the 'input' directory and modifiy it. In this example, I would like to use hdf5 instead of vtk and use the larager dimensions.
```
$ cp ./inputs/mhd/athinput.blast .
$ sed -i 's/vtk /hdf5/' athinput.blast
$ sed -i 's/VTK/HDF5/' athinput.blast
$ sed -i 's/64 /256/' athinput.blast
```

I also add the meshblock into the athinput.blast file.
```
$ vi athinput.blast
<meshblock>
nx1        = 32         # Number of zones per MeshBlock in X1-direction
nx2        = 32         # Number of zones per MeshBlock in X2-direction
nx3        = 32         # Number of zones per MeshBlock in X3-direction
```
Or, you could use the following command to add the meshblock.
```
$ sed -i 's/<hydro>/<meshblock>\nnx1        = 32         # Number of zones per MeshBlock in X1-direction\nnx2        = 32         # Number of zones per MeshBlock in X2-direction\nnx3        = 32         # Number of zones per MeshBlock in X3-direction\n\n<hydro>/' athinput.blast
```

You also need to create a PBS submission script, in order to run in kawas. The following example is using 128 cores in one node.
```
$ vi submit.sh
#!/bin/bash
###### Job name ######
#PBS -N athena
###### Output files ######
#PBS -o athena.out
#PBS -e athena.err
###### Number of nodes and cores ######
#PBS -l place=scatter
#PBS -l select=1:ncpus=128:mpiprocs=128:ompthreads=1
#PBS -l walltime=03:00:00
###### Queue name ######
#PBS -q ct128
###### Sandbox ######
#PBS -W sandbox=PRIVATE
###### Specific the shell types ######
#PBS -S /bin/bash

###### Enter this job's working directory ######
cd $PBS_O_WORKDIR

###### Load modules to setup environment ######
. /etc/profile.d/modules.sh
module purge
module add intel/2020u4 openmpi/4.1.1 hdf5/1.12.1 fftw/3.3.10

###### Run your jobs with parameters ######
if [ -n "$PBS_NODEFILE" ]; then
  if [ -f $PBS_NODEFILE ]; then
    NPROCS=`wc -l < $PBS_NODEFILE`
  fi
fi

export OMP_NUM_THREADS=1

WORKDIR=/scratch/data/$USER/athena

rm -rf $WORKDIR
mkdir -p $WORKDIR

cp ./bin/athena $WORKDIR
cp athinput.blast $WORKDIR

cd $WORKDIR

mpirun -machinefile $PBS_NODEFILE -np $NPROCS --mca opal_common_ucx_opal_mem_hooks 1 --mca pil ucu --mca bil ^tcp,openib --map-by l3cache ./athena -i athinput.blast
```

Now, you could submit your job.
```
$ qsub submit.sh
```

# Plotting
After you job is finished, you could use the Athena++ python source codes to plot image. 
```
$ cd vis/python
$ python3 plot_slice.py /scratch/data/$USER/athena/Blast.out1.00010.athdf rho athena_blast_10.png
```

The output should looks like below :
![image](https://github.com/user-attachments/assets/11fde78b-bcd9-4517-926c-605a54832b6b)

# Optimization using OpenMP
If you would like to run a bit faster, you could use more threads to run it. The following example is using 8 threads in one process. You need to modify the 'athinput.blast' input file. To change the 'num_threads' from 1 to 8.

```
num_threads = 8         # Number of OpenMP threads per process
```
And modify the submission script, to change mpi process from 128 to 16 and increase the ompthreads from 1 to 8.
```
#PBS -l select=1:ncpus=128:mpiprocs=16:ompthreads=8
```
You also need to change the environment variable OMP_NUM_THREADS from 1 to 8.
```
export OMP_NUM_THREADS=8
```
Those changes will help a bit to improve the performance.