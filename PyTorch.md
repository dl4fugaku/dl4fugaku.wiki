# Latest PyTorch on Fugaku

## PyTorch v1.13

Two prebuilt `tgz` files can be found at `/share/ra000012/vatai/fjtorch/` (`/share/ra000012` **accessible only on the login node**): `local-v1.13.tgz` and `local-v1.13-Kfast.tgz`. The difference between the "standard" and `-Kfast` version is in the different flags used for compilation (described on the Fujitsu compile instruction page).  The `venv`s in the `tgz` files should need to be extracted to `/local` (hence the name).  This means, that jobs need to be started with `pjsub --llio localtmp-size=20Gi ...` and every MPI job needs to copy and then extract the `local-v1.13.tgz` (or `-Kfast`) file to `/local`. 

### Installing `pip` packages

If additional pip packages are needed you can: untar the `tgz` file, activate the `venv`, `pip install` the required packages, re-tar `/local/venv` and `/local/opt`, and use that in the future.


### See also
- Related branch on [Fujitsu github](https://github.com/fujitsu/pytorch/tree/r1.13_for_a64fx).
- [Script](https://github.com/dl4fugaku/dl4fugaku/blob/master/recipes/fjtorch_local_build.sh) to build Fujitsu's PyTorch on Fugaku.


# Obsolete

## Pytorch v1.7
Use the following command:
```
export PATH=/home/apps/oss/PyTorch-1.7.0/bin:$PATH
export LD_LIBRARY_PATH=/home/apps/oss/PyTorch-1.7.0/lib:$LD_LIBRARY_PATH
```

