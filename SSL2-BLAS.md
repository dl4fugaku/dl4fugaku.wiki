# FJ + SSL2

If you want to use SSL2 with the FJ compiler:
```bash
# with FJ compiler
fcc -SSL2

# or for clang with omp
fcc -Nclang -SSL2BLAMP
```

## Exporting SSL2 as *.so

It is not possible to compile a Shared Object file with SSL2 as a dependency, if you link it like in the above example but there is a work around:
```bash
# without '-SSL2BLAMP'
fcc -Nclang -lfjlapackexsve -lfjomphk -lfjomp -lfj90i  -lfj90f -lfj90rt -lfjompcrt   -lfjsrcinfo  -lelf
```

# LLVM + SSL2

Linking SSL2 with LLVM
```
-fuse-ld=lld -Wl,-rpath,$(readlink -f $(dirname $(which ${MPICC}))/../lib64) -L$(readlink -f $(dirname $(which ${MPICC}))/../lib64) -Wl,-rpath=$(readlink -f $(dirname $(which clang))/../lib) -lfjlapacksve $(readlink -f $(dirname $(which ${MPICC}))/../lib64)/fjhpctag.o $(readlink -f $(dirname $(which ${MPICC}))/../lib64)/fjlang08.o $(readlink -f $(dirname $(which ${MPICC}))/../lib64)/fjomp.o -lfj90rt2 -lssl2mtsve -lfj90i -lfj90fmt_sve -lfj90f -lfjsrcinfo -lfj90rt -lfjprofcore -lfjprofomp -lm -lrt -lpthread -lelf -lz -ldl
```
