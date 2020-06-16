Spack is a package manager for supercomputers, Linux, and macOS. It makes installing scientific software easy. 

Follow docs at https://spack.io/ to get it installed.

For practical use the following workflow is recommended: 
0. Set up spack compiler
1. `spack info` to get idea about possible extra options
2. `spack spec -IL` to check if any unexpected dependecnies to be installed - it shows what will be intalled and what is already there,
3. adjust dependencies with `^` to use already installed packages if needed. For instance you have python@8.2.0 - and you install package foo which depends on python@7.4.0 - you can right foo^python@8.2.0 to reuse already installed. GOTO 2. 
4. `spack install` 

Note that `spack load gcc@version` does not make it use this gcc internally for installing packages. 

If you want to newer than system's compiler:
0. `spack compiler find` to set up a compiler / or edit compilers.yaml
1. `spack install` new compiler
2. goto 0 or set compuler explicitly for each install with `%`


### compiling on a64fx
spack detects architecture as `linux-rhel8-a64fx` which is not a valid target for gcc. use `arch=linux-rhel-aarch64` as a work-around

### Useful packages intsallable with spack on ARM

* gcc@7.4.0 (or other version)
* unzip
* hdf5 arch=$spack_arch
* axel ar
* git
* cmake  (e.g. @3.14.1)
* openblas@0.3.6
* python (last supported seems to be @3.7.3)
* py-setuptools
* py-numpy