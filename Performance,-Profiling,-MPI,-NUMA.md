# `tcmalloc` brings better performance

Python (especially pytorch) should be run like this:
```
$ LD_PRELOAD=libtcmalloc.so python # ...
```


# Running multiple MPI processes on a single node

It can happen that one wishes to run e.g. 1 MPI process per CMG, which means 4 MPI processes per node.  To do this one needs to specify both
number of nodes and number of MPI processes.  As an example, to run a program with 8 ranks, 1 MPI processes per CMG each, which means 2 nodes with 4 MPI processes each, one would add to the beginning of the submission script, lines similar to these :

```
#PJM -L "node=1"
#PJM --mpi "proc=4" 
```


# Checking the layout of cores per MPI process

Try something like this:
```
LOGIN_NODE $ pjsub --interact --llio sharedtmp-size=80Gi --mpi "proc=4" -L "node=1,rscunit=rscunit_ft01,rscgrp=int,elapse=2:00:00" --sparam wait-time=1000
...
COMPUTE_NODE $ mpirun env | grep FLIB_AFF
FLIB_AFFINITY_ON_PROCESS=12,13,14,15,16,17,18,19,20,21,22,23
FLIB_AFFINITY_ON_PROCESS=48,49,50,51,52,53,54,55,56,57,58,59
FLIB_AFFINITY_ON_PROCESS=36,37,38,39,40,41,42,43,44,45,46,47
FLIB_AFFINITY_ON_PROCESS=24,25,26,27,28,29,30,31,32,33,34,35
```


# Faster storage

The `pjsub --llio sharedtmp-size=80Gi` `pjsub` switch or equivalently
`#PJM --llio sharedtmp-size=80Gi` inside the submission scripts
allocates fast temporary storage (SSDs) shared between all allocated nodes.

If you do `--llio sharedtmp-size=XX` then the llio storage is `/share`, 
while for `--llio localtmp-size=XX` it is `/local`.


# NUMA commands

Disclaimer: This is generally discouraged, but can be useful for
experimenting.  To achieve something similar you need to [Running
multiple MPI processes on a single
node](#running-multiple-mpi-processes-on-a-single-node).

You can use this `run_on_cmg` to run on a single CMG:
```
$ cat run_on_cmg
OMP_NUM_THREADS=12 numactl -N 4 -m 4 $@
```
The following command (on Fugaku compute node) shows where the 4s come from:
```
$ numactl --show
policy: default
preferred node: current
physcpubind: 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 
cpubind: 4 5 6 7 
nodebind: 4 5 6 7 
membind: 4 5 6 7 
```

If you need to run 1 core on each CMG: 
```bash
OMP_NUM_THREADS=4 numactl -l -C 12,24,36,48 <cmd>
```


# Interleaved memory

Usually 4PPN (processes per node) i.e. one process per CMG is optimal, however some apps benefit from 1PPN.  In this situation you might want to experiment with interleaved memory:
```bash
mpirun -mca plm_ple_memory_allocation_policy interleave_all app args
```


# Profiling

TODO: look up and write nice examples for the following:
- `xospastop`
- they do counter collection, cool command `pjstat -S --history <jobID>`

# Likwid

At the moment of writing, Likwid is [unable to determine the correct number of Hardware Threads](https://github.com/RRZE-HPC/likwid/issues/565) due to inactive/phantom threads. So we have to make a little modification to the code:

```diff
diff --git a/src/topology_hwloc.c b/src/topology_hwloc.c
index 1b1c65e2..bcee4751 100644
--- a/src/topology_hwloc.c
+++ b/src/topology_hwloc.c
@@ -352,6 +352,7 @@ hwloc_init_cpuInfo(cpu_set_t cpuSet)
     {
         cpuid_topology.numHWThreads = count;
     }
+    cpuid_topology.numHWThreads = 60;
 #endif
     count = likwid_sysfs_list_len("/sys/devices/system/cpu/online");
     if ((count > cpuid_topology.numHWThreads) && (!getenv("HWLOC_FSROOT")))
```

To build the project on Fugaku, we have to make the following modifications to the config file then run `make && make install` as usual. **IMPORTAN** substitute your group and user ID for `chown`.

```diff
diff --git a/config.mk b/config.mk
index fc0a54de..9ed64900 100644
--- a/config.mk
+++ b/config.mk
@@ -8,15 +8,15 @@
 # configuration options setup steps.
 # Supported: GCC, CLANG, ICC, MIC (ICC), GCCX86 (for 32bit systems)
 # GCCARMv8, GCCARMv7 and GCCPOWER
-COMPILER = GCC#NO SPACE
+COMPILER = FCC#NO SPACE
 
 # Path were to install likwid
-PREFIX ?= /usr/local#NO SPACE
+PREFIX ?= /local/likwid#NO SPACE
 
 # Set the default mode for MSR access.
 # This can usually be overriden on the commandline.
 # Valid values are: direct, accessdaemon and perf_event
-ACCESSMODE = accessdaemon#NO SPACE
+ACCESSMODE = perf_event#NO SPACE
 
 # Build Fortran90 module interface for Marker API. Adopt Fortran compiler
 # in ./make/include_<COMPILER>.mk if necessary. Default: ifort (even for
@@ -83,7 +83,7 @@ INSTALLED_APPDAEMON = $(INSTALLED_PREFIX)/lib/likwid-appDaemon.so#NO SPACE
 # chown installed tools to this user/group
 # if you change anything here, make sure that the user/group can access
 # the MSR devices and (on Intel) the PCI devices.
-INSTALL_CHOWN = -g root -o root#NO SPACE
+INSTALL_CHOWN = -g ra***** -o u*****#NO SPACE
 
 # uncomment to optionally set external lua@5.2 or lua@5.3:
 # default is use internally provide lua
@@ -116,10 +116,10 @@ MAX_NUM_CLIARGS = 16384
 
 # Paths to some configuration files that can be used to overwrite some
 # array lengths defined at compilation
-CFG_FILE_PATH = /etc/likwid.cfg
+CFG_FILE_PATH = /local/etc/likwid.cfg
 # With the likwid-genTopoCfg it is possible to store the topology of a system
 # in a file to avoid re-reading all topology informations again
-TOPO_FILE_PATH = /etc/likwid_topo.cfg
+TOPO_FILE_PATH = /local/etc/likwid_topo.cfg
 
 # Versioning Information
 # The libraries are named liblikwid.<VERSION>.<RELEASE>
```

