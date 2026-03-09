# Can't profile torch

As far as we know, `fapp` cannot be used to profile PyTorch performance.
There are two main problems with it:
- The binaries (both `python` and torch) need to be compiled/linked with the `fapp` libs;
- When running the profiler, one runs: `fapp <options> python script.py`.
  This profiles the `python` binary, and when torch forks, the profile data is not collected properly as stated in the [Profiler User's Guide, section 2.1.3 Compilation](https://www.fugaku.r-ccs.riken.jp/doc_root/en/manuals/tcsds-1.2.36/lang/Tool/j2ul-2568-01enz0.pdf)

# Malformed version string causes doesn't allow `datasets` to be loaded

The output of `python -c "import platform; print(platform.python_version())"` is `3.9.15+` and this is not parsed by `packaging.version` properly so when loading `datasets` the comparison of python versions fails (see `__init__.py` of `datasets`).
The solution is probably to modify the `PY_VERSION` in `Include/patchlevel.h` before compiling (suggestion would be to modify it to `3.9.15+fj`).


# Installing and running `mpi4py`

```bash
env MPICC=mpifcc pip install mpi4py --no-cache-dir --no-binary mpi4py
```

And before running:
```
export LD_PRELOAD=/usr/lib/FJSVtcs/ple/lib64/libpmix.so
mpiexec -n 8 python3 mpi-sample.py # for example
```
[Source](https://docs.fugaku.r-ccs.riken.jp/ja/user_guides/lang_0.3/ScriptingLanguage/PythonEnvironment3.html?highlight=pmix]

# Share Object (`.so) + SSL2
​
To compiling a Shared Object (`.so`) which uses SSL2:
```bash
# without '-SSL2BLAMP'
fcc -Nclang -lfjlapackexsve -lfjomphk -lfjomp -lfj90i  -lfj90f -lfj90rt -lfjompcrt   -lfjsrcinfo  -lelf
```
​
# LLVM + SSL2
​
When linking SSL2 with LLVM use these flags:
```
-fuse-ld=lld -Wl,-rpath,$(readlink -f $(dirname $(which ${MPICC}))/../lib64) -L$(readlink -f $(dirname $(which ${MPICC}))/../lib64) -Wl,-rpath=$(readlink -f $(dirname $(which clang))/../lib) -lfjlapacksve $(readlink -f $(dirname $(which ${MPICC}))/../lib64)/fjhpctag.o $(readlink -f $(dirname $(which ${MPICC}))/../lib64)/fjlang08.o $(readlink -f $(dirname $(which ${MPICC}))/../lib64)/fjomp.o -lfj90rt2 -lssl2mtsve -lfj90i -lfj90fmt_sve -lfj90f -lfjsrcinfo -lfj90rt -lfjprofcore -lfjprofomp -lm -lrt -lpthread -lelf -lz -ldl
```
