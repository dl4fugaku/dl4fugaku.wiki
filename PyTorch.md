# Latest PyTorch on Fugaku

On a login node copy the shared PyTorch tar file and start an interactive session (with only 1 node):
```sh
# only available on login node!
cp /share/ra000012/vatai/fjtorch/local-v1.13.tgz .
# get an interactive session
pjsub -g $(stat . -c %G) -x PJM_LLIO_GFSCACHE=/vol0004 \
  --interact --sparam wait-time=60 -L elapse=1:00:00 \
  --llio localtmp-size=10Gi \
  -L node=1
```

On the compute node, in the interactive session, create a new tar file with the with the packages required by your project (`local-v1.13-fairscale-mod.tgz` in the example below):
```
cp local-v1.13.tgz /local/
tar -xzf /local/local-v1.13.tgz -C /local/
source /local/venv/bin/activate
pip install fairscale # fairscale is just an example
tar -czf /local/local-v1.13-fairsclae-mod.tgz -C /local opt venv
cp /local/local-v1.13-fairsclae-mod.tgz .
```

On the login node copy the `mpicp` utility which can be used to copy a single file quickly to many nodes using MPI.
```
cp /share/ra000012/vatai/mpicp .
```

Create a minimal job submission script which uses the custom tar `local-v1.13-fairscale-mod.tgz`:
```
cat << EOF > fsub.sh
#!/usr/bin/bash

# Don't create empty MPI output files
PLE_MPI_STD_EMPTYFILE="off"

echo "Copy tgz on each node (not each rank!)" 
mpirun -of-proc %n.%j.copy ./mpicp local-v1.13-fairsclae-mod.tgz /local/

echo "Untar tgz on each node (not each rank!)"
mpirun -of-proc %n.%j.untar bash -c '[ \$PLE_RANK_ON_NODE == 0 ] && 
  tar -xzf /local/local-v1.13-fairsclae-mod.tgz -C /local'

echo "Activate venv"
source /local/venv/bin/activate

echo "Launch python script"
mpirun -of-proc %n.%j.myscript python -c "import fairscale; print(fairscale.__version__)"

EOF
```

Edit the newly creaetd `fsub.sh` as necessary and launch it using:
```
pjsub -g $(stat . -c %G) -x PJM_LLIO_GFSCACHE=/vol0004 -L elapse=0:10:00 \
  --llio localtmp-size=10Gi \
  -L node=2 --mpi proc=8 \
  fsub.sh
```


## Details

Two prebuilt `tgz` files can be found at `/share/ra000012/vatai/fjtorch/` (`/share/ra000012` **accessible only on the login node**): `local-v1.13.tgz` and `local-v1.13-Kfast.tgz`. The difference between the "standard" and `-Kfast` version is in the different flags used for compilation (described on the Fujitsu compile [instruction page](https://github.com/fujitsu/pytorch/wiki/PyTorch-DNNL_aarch64-build-manual-for-FUJITSU-Software-Compiler-Package-(PyTorch-v1.10.1)#33-a-build-pytorch)).  The `venv`s in the `tgz` files should need to be extracted to `/local` (hence the name).  This means, that jobs need to be started with `pjsub --llio localtmp-size=20Gi ...` and every MPI job needs to copy and then extract the `local-v1.13.tgz` (or `-Kfast`) file to `/local`. 


## See also
- Related branch on [Fujitsu github](https://github.com/fujitsu/pytorch/tree/r1.13_for_a64fx).
- [Script](https://github.com/dl4fugaku/dl4fugaku/blob/master/recipes/fjtorch_local_build.sh) to build Fujitsu's PyTorch on Fugaku.


# Obsolete

## Pytorch v1.7
Use the following command:
```
export PATH=/home/apps/oss/PyTorch-1.7.0/bin:$PATH
export LD_LIBRARY_PATH=/home/apps/oss/PyTorch-1.7.0/lib:$LD_LIBRARY_PATH
```

