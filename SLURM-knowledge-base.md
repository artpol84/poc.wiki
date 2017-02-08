# Verification
## stepds/Valgrind (thanks to Danny for the info)
Alter [src/slurmd/common/slurmstepd_init.h](https://github.com/SchedMD/slurm/blob/master/src/slurmd/common/slurmstepd_init.h) [here](https://github.com/SchedMD/slurm/blob/master/src/slurmd/common/slurmstepd_init.h#L48:L52):
```C
#define SLURMSTEPD_MEMCHECK 0 /* Run slurmstepd without memory checks */
//#define SLURMSTEPD_MEMCHECK 1 /* Run slurmstepd with memcheck */
//#define SLURMSTEPD_MEMCHECK 2 /* Run slurmstepd with valgrind/memcheck */
//#define SLURMSTEPD_MEMCHECK 3 /* Run slurmstepd with valgrind/drd */
//#define SLURMSTEPD_MEMCHECK 4 /* Run slurmstepd with valgrind/helgrind */
```
It also supports [LLNL MemcheckView](http://computation.llnl.gov/casc/tool_gear/memcheckview.html) through the 1 `SLURMSTEPD_MEMCHECK 1 /* Run slurmstepd with memcheck */` option.