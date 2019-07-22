Spack is a package manager for supercomputers, Linux, and macOS. It makes installing scientific software easy. 

Follow docs at https://spack.io/ to get it installed.

For practical use the following workflow is recommended: 

1. `slack info` to get idea about possible extra options
2. `spack spec -IL` to check if any unexpected dependecnies to be installed - it shows what will be intalled and what is already there,
3. adjust deps with `^` to use already installed if needed, starting from the leaf of each branch, goto 2
4. `spack install` 

Note that `spack load gcc@version` does not make it use this gcc internally for installing packages. 

Specify compiler explicitly with `%` or set it with `spack compiler`