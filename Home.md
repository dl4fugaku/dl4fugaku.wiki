Welcome to the dl4fugaku wiki!

**When searching**, it is recommended to **expand the page titles** on the right (by clicking on all the small triangles left of the page titles). This way the search bar above them also searches for the (sub)section titles!

# Fugaku primer

Simple check and interactive node:

```bash
cd /home/ra000012/data/
pjsub --interact --sparam wait-time=unlimited -x PJM_LLIO_GFSCACHE=/vol0004 -g ra000012 --llio localtmp-size=10Gi -L "node=1,elapse=1:00:00" --mpi proc=1
```