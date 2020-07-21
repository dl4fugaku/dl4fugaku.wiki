Spack is a package manager for supercomputers, Linux, and macOS. It makes installing scientific software easy. 

Follow docs at https://spack.io/ to get it installed.

For practical use the following workflow is recommended: 
0. Set up spack compiler
1. `spack info` to get idea about possible extra options
2. `spack spec -IL` to check if any unexpected dependecnies to be installed - it shows what will be intalled and what is already there,
3. adjust dependencies with `^` to use already installed packages if needed. For instance you have python@8.2.0 - and you install package foo which depends on python@7.4.0 - you can right foo^python@8.2.0 to reuse already installed. GOTO 2. 
4. `spack install` 

Note that `spack load gcc@version` does not make spack use this version of gcc internally for installing packages. 

If you want to newer than system's compiler:
0. `spack compiler find` to set up a compiler / or edit compilers.yaml
1. `spack install` new compiler
2. goto 0 or set compiler explicitly for each install with `%`


### compiling with gcc on a64fx
(this might be salved in new spack already) spack detects architecture as `linux-rhel8-a64fx` which is not a valid target for gcc. use `arch=linux-rhel-aarch64` as a work-around

### setting up Fujitsu compiler and BLAS library
after spack compilers find edit ~/.spack/linux/compilers.yaml:
```
- compiler:
    spec: fj@4.2.0
    modules: [lang/tcsds-1.2.26]
    paths:
      cc: fcc
      cxx: FCC
      f77: frt
      fc: frt
    flags: {}
    operating_system: rhel8
    target: aarch64
    environment:
      set:
        fcc_ENV: -Nclang
        FCC_ENV: -Nclang
    extra_rpaths: []
```
For fujitsu-mpi, edit $SPACK_ROOT/etc/spack/packages.yaml
```
packages:
  all:
    providers:
      mpi: [fujitsu-mpi, openmpi, mpich]
   fujitsu-mpi:
     modules:
       fujitsu-mpi@4.2.0%fj arch=linux-rhel8-a64fx: lang/tcsds-1.2.26
```

### Some other installable packages
* gcc@7.4.0 (or other version)
* unzip
* hdf5
* axel
* git
* cmake
* openblas (though it is not as performant as SSL2)
* python
* py-setuptools
* py-numpy