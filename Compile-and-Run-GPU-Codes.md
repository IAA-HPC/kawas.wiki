Before you use the [Kawas GPU nodes](https://hpc.tiara.sinica.edu.tw/#gpucluster), you need to know what hardware it is. Each node of the GPU nodes installed 8 [NVIDIA A100-SXM4-80GB](https://www.nvidia.com/en-us/data-center/a100/). You also need to know the “[[CUDA Perform link‐time optimization of device code]]“.

##### Table of Contents
- [Prepare to Run GPU Programs](#prepare-to-run-gpu-programs)
- [CUDA Environment Alias](#cuda-environment-alias)
- [Performance Tips](#performance-tips)
- [GPU Bind via GPUID Wrapper](#gpu-bind-via-gpuid-wrapper)
- [GPU Submission Script](#gpu-submission-script)

# Prepare to Run GPU Programs
At kawas head node itself has NO GPU cards and NO [CUDA Toolkit](https://developer.nvidia.com/cuda-toolkit) installed. You need to submit an interactive job to compile your GPU codes. If you just need to commpile your GPU codes and without doing short GPU test you could use the following command “[qsub](https://hpc.tiara.sinica.edu.tw/kawas-service-overview/user-guide/pbs-queue-commands/concepts-and-introducing-pbs/) -I -N compile_CUDA_codes -q [gp1d](https://hpc.tiara.sinica.edu.tw/wp/kawas-service-overview/user-guide/queue-computing-sources/queue-computing-resource-usage-instructions/) -l select=1:ncpus=1:ngpus=0” to get the GPU environment ready. The upper case “-I” means interactive job. The “-N” means job name. The “-q gp1d” is request GPU nodes.

```
[someuser@kawas ~]$ qsub -I -N compile_CUDA_codes -q gp1d -l select=1:ncpus=1:ngpus=0
qsub: waiting for job 12021.kawas to start
qsub: job 12021.kawas ready

[someuser@kawas17 ~]$
```

You will be assigned to one of GPU nodes (kawas17 & kawas18). You also need to load the cuda module in order to set the CUDA Toolkit environment. The following is the example :

```
[someuser@kawas17 ~]$ module add cuda/11.8
[someuser@kawas17 ~]$ which nvcc
/usr/local/cuda-11.8/bin/nvcc
[someuser@kawas17 ~]$ echo $CUDA_DIR
/usr/local/cuda-11.8
```

Once you have the cuda module, you may also need to load compiler and mpi library.
```
[someuser@kawas17 ~]$ module load gcc/11.2.0 openmpi/4.1.1
[someuser@kawas17 ~]$ module list
Currently Loaded Modulefiles:
 1) use.own   2) cuda/11.8   3) gcc/11.2.0   4) openmpi/4.1.1
[someuser@kawas17 ~]$ which mpicc
/software/opt/openmpi/4.1.1/gcc/11.2.0/cuda/11.8/bin/mpicc
```

Beware, the modules loaded order does matter. If you do not load the cuda module first, your environment will be not able to compile codes, correctly. You could check which mpicc you are using. If you see the path included something cuda which is good to go.

In the current interactive mode (“qsub -I -N compile_CUDA_codes -q gp1d -l select=1:ncpus=1:ngpus=0“) which is not to request GPU cards at all. So, you could not see any GPU card infomation for the terminal.
```
[someuser@kawas17 ~]$ nvidia-smi
No devices were found
```

No worry. Your GPU codes still be able to compile without problems. If you would like to make sure your GPU binaray, you could use the ldd command to check the shared libraries required by your GPU binaray.
```
[someuser@kawas17 fargo3d_bjq]$ ldd fargo3d
	linux-vdso.so.1 (0x00007ffdecfdf000)
	libm.so.6 => /usr/lib64/libm.so.6 (0x000014c5ac57a000)
	libcudart.so.11.0 => /usr/local/cuda-11.8/lib64/libcudart.so.11.0 (0x000014c5ac2d3000)
	libstdc++.so.6 => /software/opt/gcc/11.2.0/lib64/libstdc++.so.6 (0x000014c5abebd000)
	libmpi.so.40 => /software/opt/openmpi/4.1.1/gcc/11.2.0/cuda/11.8/lib/libmpi.so.40 (0x000014c5ab9b0000)
	libpthread.so.0 => /usr/lib64/libpthread.so.0 (0x000014c5ab790000)
	libc.so.6 => /usr/lib64/libc.so.6 (0x000014c5ab3ca000)
	/lib64/ld-linux-x86-64.so.2 (0x000014c5ac8fc000)
	libdl.so.2 => /lib64/libdl.so.2 (0x000014c5ab1c6000)
	librt.so.1 => /lib64/librt.so.1 (0x000014c5aafbe000)
	libgcc_s.so.1 => /software/opt/gcc/11.2.0/lib64/libgcc_s.so.1 (0x000014c5aada5000)
	libhcoll.so.1 => /opt/mellanox/hcoll/lib/libhcoll.so.1 (0x000014c5aaa75000)
	libocoms.so.0 => /opt/mellanox/hcoll/lib/libocoms.so.0 (0x000014c5aa828000)
	liblustreapi.so.1 => /usr/lib64/liblustreapi.so.1 (0x000014c5aa5e8000)
	libopen-rte.so.40 => /software/opt/openmpi/4.1.1/gcc/11.2.0/cuda/11.8/lib/libopen-rte.so.40 (0x000014c5aa2c2000)
	libpbs.so.0 => /opt/pbs/lib/libpbs.so.0 (0x000014c5aa04b000)
	libcrypto.so.1.1 => /usr/lib64/libcrypto.so.1.1 (0x000014c5a9b62000)
	libcrypt.so.1 => /usr/lib64/libcrypt.so.1 (0x000014c5a9939000)
	libopen-orted-mpir.so => /software/opt/openmpi/4.1.1/gcc/11.2.0/cuda/11.8/lib/libopen-orted-mpir.so (0x000014c5a9737000)
	libopen-pal.so.40 => /software/opt/openmpi/4.1.1/gcc/11.2.0/cuda/11.8/lib/libopen-pal.so.40 (0x000014c5a9233000)
	libucp.so.0 => /usr/lib64/libucp.so.0 (0x000014c5a8f58000)
	libuct.so.0 => /usr/lib64/libuct.so.0 (0x000014c5a8d1c000)
	libucm.so.0 => /usr/lib64/libucm.so.0 (0x000014c5a8b02000)
	libucs.so.0 => /usr/lib64/libucs.so.0 (0x000014c5a875f000)
	libxpmem.so.0 => /usr/lib64/libxpmem.so.0 (0x000014c5a855c000)
	librdmacm.so.1 => /usr/lib64/librdmacm.so.1 (0x000014c5a8341000)
	libibverbs.so.1 => /usr/lib64/libibverbs.so.1 (0x000014c5a8121000)
	libnl-3.so.200 => /usr/lib64/libnl-3.so.200 (0x000014c5a7efe000)
	libnl-route-3.so.200 => /usr/lib64/libnl-route-3.so.200 (0x000014c5a7c6c000)
	libutil.so.1 => /usr/lib64/libutil.so.1 (0x000014c5a7a68000)
	libz.so.1 => /usr/lib64/libz.so.1 (0x000014c5a7850000)
	liblnetconfig.so.4 => /usr/lib64/liblnetconfig.so.4 (0x000014c5a761d000)
	libyaml-0.so.2 => /usr/lib64/libyaml-0.so.2 (0x000014c5a73fd000)
	libreadline.so.7 => /usr/lib64/libreadline.so.7 (0x000014c5a71ae000)
	libnl-genl-3.so.200 => /usr/lib64/libnl-genl-3.so.200 (0x000014c5a6fa7000)
	libkeyutils.so.1 => /usr/lib64/libkeyutils.so.1 (0x000014c5a6da3000)
	libnuma.so.1 => /usr/lib64/libnuma.so.1 (0x000014c5a6b97000)
	libtinfo.so.6 => /usr/lib64/libtinfo.so.6 (0x000014c5a696a000)
```

Once you have compiled your GPU codes, you could exit your interactive mode. Just use “exit” command to quit the interactive job.
```
[someuser@kawas17 ~]$ exit
logout

qsub: job 12021.kawas completed
```

If you need to compile and debug your GPU codes, you could use the following command “[qsub](https://hpc.tiara.sinica.edu.tw/kawas-service-overview/user-guide/pbs-queue-commands/concepts-and-introducing-pbs/) -I -N debug_CUDA_codes -q gp1d -l select=1:ncpus=1:mpiprocs=1:ngpus=1” to enter the environment.
```
[someuser@kawas ~]$ qsub -I -N debug_CUDA_codes -q gp1d -l select=1:ncpus=1:mpiprocs=1:ngpus=1
qsub: waiting for job 12022.kawas to start
qsub: job 12022.kawas ready

[someuser@kawas17 ~]$ nvidia-smi
Sat May 13 17:04:24 2023
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 520.61.05    Driver Version: 520.61.05    CUDA Version: 11.8     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|                               |                      |               MIG M. |
|===============================+======================+======================|
|   0  NVIDIA A100-SXM...  Off  | 00000000:8B:00.0 Off |                    0 |
| N/A   46C    P0    67W / 400W |     31MiB / 81920MiB |      0%      Default |
|                               |                      |             Disabled |
+-------------------------------+----------------------+----------------------+

+-----------------------------------------------------------------------------+
| Processes:                                                                  |
|  GPU   GI   CI        PID   Type   Process name                  GPU Memory |
|        ID   ID                                                   Usage      |
|=============================================================================|
|    0   N/A  N/A     73529      C   nvidia-cuda-mps-server             28MiB |
+-----------------------------------------------------------------------------+
You will see one GPU card is assigned to you. The GPU card ID is in the “CUDA_VISIBLE_DEVICES” environment variable.

[someuser@kawas17 ~]$ echo $CUDA_VISIBLE_DEVICES
GPU-46d12b2f-3f9b-363c-4b6c-b99ee4640e3c
[someuser@kawas17 ~]$ nvidia-smi -L
GPU 0: NVIDIA A100-SXM4-80GB (UUID: GPU-46d12b2f-3f9b-363c-4b6c-b99ee4640e3c)
```

# CUDA Environment Alias
There are two aliases for the above commmands on the kawas head node, you could you see the below:
```
alias cudadev=’qsub -I -N debug_CUDA_codes -q gp1d -l select=1:ncpus=1:ngpus=1′
alias cudaenv=’qsub -I -N compile_CUDA_codes -q gp1d -l select=1:ncpus=1:ngpus=0′
```
Once, you enter the kawas GPU node, you also need to load cuda module.

# Performance Tips
In order to execute your GPU program faster, you better to check the GPU card binded to which CPU cores. The “nvidia-smi topo –matrix” command allows you to see the CPU Affinity. The “CPU Affinity” is displayed “84-95” vaule by the following example.
```
[someuser@kawas17 ~]$ nvidia-smi topo --matrix
	GPU0	mlx5_0	mlx5_1	mlx5_2	CPU Affinity	NUMA Affinity
GPU0	 X 	SYS	SYS	SYS	84-95	7
mlx5_0	SYS	 X 	SYS	SYS
mlx5_1	SYS	SYS	 X 	PIX
mlx5_2	SYS	SYS	PIX	 X

Legend:

  X    = Self
  SYS  = Connection traversing PCIe as well as the SMP interconnect between NUMA nodes (e.g., QPI/UPI)
  NODE = Connection traversing PCIe as well as the interconnect between PCIe Host Bridges within a NUMA node
  PHB  = Connection traversing PCIe as well as a PCIe Host Bridge (typically the CPU)
  PXB  = Connection traversing multiple PCIe bridges (without traversing the PCIe Host Bridge)
  PIX  = Connection traversing at most a single PCIe bridge
  NV#  = Connection traversing a bonded set of # NVLinks
```
You better to bind the CPU Affinity core when you launch your GPU program. There are some methods to bind CPU with your program.

# GPU Bind via cpu-set
The following method is using openmpi “–cpu-set” option to bind CPU core. This method is not recommend to use. Becasue, when you use multi-GPUs, you may not know which GPU binds to which CPU. Just give you an idea how to bind GPU program to CPU core.
```
$ mpirun --mca opal_common_ucx_opal_mem_hooks 1 --cpu-set 84 -machinefile $PBS_NODEFILE -np 1 ./foo
```
# GPU Bind via Wrapper
Suggest you also could code a CPU wrapper script to bind CPU, automatically. If you are using Open MPI, you may reference the following [gpubind4kawas.sh](https://raw.githubusercontent.com/hctseng04/hpc/main/scripts/gpubind4kawas.sh) script :
```
[someuser@kawas ~]$ cat gpubind4kawas.sh
#!/bin/bash

MYHOST=`hostname -s`
IFS=',' declare -a 'CUDA_VISIBLE_DEVICES_CPU=($CUDA_VISIBLE_DEVICES)'
IFS=',' declare -a 'CUDA_VISIBLE_DEVICES_GPUID=($CUDA_VISIBLE_DEVICES)'

# kawas17
KAWAS17_ARRY_GPU_LISTS=( "GPU-2e21eb45-f755-8aba-505e-39c416840ee9"
                         "GPU-31dae178-30f1-99c9-a5f7-6026c15e323c"
                         "GPU-6c085808-de42-2c2c-a61c-c16f14d5b8ee"
                         "GPU-d075e29e-0b5d-400b-fdd8-16c9a450547f"
                         "GPU-3c07068f-1176-1bb1-b96c-488d02825e41"
                         "GPU-46d12b2f-3f9b-363c-4b6c-b99ee4640e3c"
                         "GPU-ca20f41b-4695-76df-d68f-a35264862b0c"
                         "GPU-40893529-3837-da6d-5a31-ee7e260bd88d" )

# kawas18
KAWAS18_ARRY_GPU_LISTS=( "GPU-e92922b4-7ce8-170d-7146-df51111da887"
                         "GPU-357c1158-ec85-58fe-9db5-c7e010adca8c"
                         "GPU-ec72e6df-a580-7c46-d5ca-dc82ca37723a"
                         "GPU-d28e1ae3-12a0-5ed7-afa2-50127add4b92"
                         "GPU-82f43607-b06f-4976-b0b9-b523571019e9"
                         "GPU-0fefae63-984c-dff5-215e-2493047ae1c0"
                         "GPU-ea781671-2ee1-d8ac-3224-481097dd3f0d"
                         "GPU-b694d9a3-6df2-9937-94a0-e9795f1dfad2" )

ARRY_GPU_CPUBIND_LISTS=( 36 42 12 18 84 90 60 66 )

if [ $MYHOST == "kawas17" ]
then
    MYHOST_ARRY_GPU_LISTS=("${KAWAS17_ARRY_GPU_LISTS[@]}")
elif [ $MYHOST == "kawas18" ]
then
    MYHOST_ARRY_GPU_LISTS=("${KAWAS18_ARRY_GPU_LISTS[@]}")
else
    exit 1
fi

arraylength=${#CUDA_VISIBLE_DEVICES_CPU[@]}

for (( i=0; i<${arraylength}; i++ ));
do
    for j in "${!MYHOST_ARRY_GPU_LISTS[@]}"; do
        if [ ${CUDA_VISIBLE_DEVICES_CPU[i]} == ${MYHOST_ARRY_GPU_LISTS[j]} ]
        then
            CUDA_VISIBLE_DEVICES_CPU[i]=${ARRY_GPU_CPUBIND_LISTS[j]}
	          CUDA_VISIBLE_DEVICES_GPUID[i]=$j
            break
        fi
    done
done

#export CUDA_VISIBLE_DEVICES_BINDCPU=`echo $(echo ${CUDA_VISIBLE_DEVICES_CPU[@]}) | tr ' ' ','`

#echo ${CUDA_VISIBLE_DEVICES_GPUID[@]}

CPU=${CUDA_VISIBLE_DEVICES_CPU[$OMPI_COMM_WORLD_LOCAL_RANK]}

numactl -a -l --physcpubind="${CPU}" $@
```
This scirpt already pre-defined kawas GPU nodes’ GPU IDs. In your job submission script, you could use the gpubind4kawas.sh script like below :
```
mpirun --mca opal_common_ucx_opal_mem_hooks 1 -machinefile $PBS_NODEFILE -np ${NPROCS} --bind-to none --report-bindings  --mca pml ucx --mca btl '^openib' --oversubscribe ./gpubind4kawas.sh ./foo
```

# GPU Bind via GPUID Wrapper
Each kawas GPU node has 8 GPU cards and 96 CPU cores. If you only run 8 GPU cards jobs, you could use hard codes to bind your GPUs to CPUs. Not all GPU codes are suitable for this settings. This example is only good for those not need to direct communication between GPUs. The following [gpu-bind.sh](https://raw.githubusercontent.com/hctseng04/hpc/main/scripts/gpu-bind.sh) script for you reference :
```
[someuser@kawas ~]$ cat gpu-bind.sh
#!/bin/bash

case $OMPI_COMM_WORLD_LOCAL_RANK in
0|8)
  export CUDA_VISIBLE_DEVICES=0
  CPUS="36"
  ;;
1|9)
  export CUDA_VISIBLE_DEVICES=1
  CPUS="40"
  ;;
2|10)
  export CUDA_VISIBLE_DEVICES=2
  CPUS="12"
  ;;
3|11)
  export CUDA_VISIBLE_DEVICES=3
  CPUS="16"
  ;;
4|12)
  export CUDA_VISIBLE_DEVICES=4
  CPUS="84"
  ;;
5|13)
  export CUDA_VISIBLE_DEVICES=5
  CPUS="88"
  ;;
6|14)
  export CUDA_VISIBLE_DEVICES=6
  CPUS="60"
  ;;
7|15)
  export CUDA_VISIBLE_DEVICES=7
  CPUS="64"
  ;;
*)
  echo usage .. unexpected default case ...
  exit 1
esac
numactl -a -l --physcpubind="${CPUS}" $@
```
If you execute your GPU program without binding CPU cores, you still able to run the GPU program. You just could not take advantages from the GPU nodes.

# GPU Submission Script
The following is an example script to submit a GPU job by using 8 GPU cards :
```
#!/bin/bash
###### Job name ######
#PBS -N GPU_test
###### Output files ######
#PBS -o GPU_test-run8.out
#PBS -e GPU_test-run8.err
###### Number of nodes and cores ######
#PBS -l select=1:ncpus=8:mpiprocs=8:ngpus=8
###### Specify how many hours do you need ######
#PBS -l walltime=12:00:00
###### Queue name ######
#PBS -q gp1d
###### Sandbox ######
#PBS -W sandbox=PRIVATE
###### Sends mail to yourself when the job begins and ends ######
#PBS -M someuser@asiaa.sinica.edu.tw
#PBS -m be
###### Specific the shell types ######
#PBS -S /bin/bash

###### Enter this job's working directory ######
cd $PBS_O_WORKDIR

###### Load modules to setup environment ######
. /etc/profile.d/modules.sh
module purge
module add cuda/11.8
module add intel/2020u4 openmpi/4.1.1

###### Run your jobs with parameters ######
if [ -n "$PBS_NODEFILE" ]; then
  if [ -f $PBS_NODEFILE ]; then
    NPROCS=`wc -l < $PBS_NODEFILE`
  fi
fi

export OMP_NUM_THREADS=1

mpirun --mca opal_common_ucx_opal_mem_hooks 1 -machinefile $PBS_NODEFILE -np ${NPROCS} ./foo
If you would like to run fewer GPU cards, just modify the following X value of the submission script : “#PBS -l select=1:ncpus=X:mpiprocs=X:ngpus=X”
```

> Note : There only two kawas GPU nodes. Highly recommended you to run the production mode in kawas nodes. If you would like to develop GPU codes, you better to use gp GPU nodes or use fewer GPU cards. If kawas GPU nodes are too busy, please use [NCHC GPU](https://iservice.nchc.org.tw/nchc_service/nchc_service_twcc.php) in stead of the kawas GPU nodes.