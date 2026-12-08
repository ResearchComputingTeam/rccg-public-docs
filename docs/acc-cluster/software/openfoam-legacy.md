---
tags: [software, openfoam]
---

# OpenFOAM (legacy: OpenFOAM-in-Box 20.09v2-era toolchain)

*Last verified: 2026-12-08*

## What it is

This is a Linux build of OpenFOAM Foundation OpenFOAM-dev, pinned to
[commit `8a1017cb1563995b7ffec978001c211242cbb382`](https://github.com/OpenFOAM/OpenFOAM-dev/commit/8a1017cb1563995b7ffec978001c211242cbb382)
(19 March 2020). The commit belongs to the OpenFOAM-dev source repository; it does
not specify the platform of an OpenFOAM-in-Box laptop package. This ACC installation
aims to reproduce an almost equivalent toolchain to the one used with OpenFOAM-in-Box
20.09v2 on a user's laptop. ThirdParty-dev is pinned to January 2020.

This frozen legacy snapshot is provided for reproducing older cases and comparing
results with Windows or laptop runs. It is not a current release and is not updated.
Solvers, utilities and dictionaries differ from current OpenFOAM releases.

The build uses GCC 10.5.0 and Open MPI 4.1.6, with `WM_MPLIB=SYSTEMOPENMPI`,
double precision and 32-bit labels (`linux64GccDPInt32Opt`). It includes 204
applications.

It does not include swak4Foam, other add-ons, or ParaView from ThirdParty.

## Loading it

Load the module:

```bash
module load openfoam/dev-8a1017cb1
```

The module sets the compiler, MPI, `PATH`, `LD_LIBRARY_PATH`, and the `WM_*` and
`FOAM_*` variables. Do not source an OpenFOAM bashrc yourself.

Do not load another compiler or MPI module alongside OpenFOAM. If an Open MPI module
was loaded first, loading OpenFOAM fails with a conflict error. Unload the other MPI
module, or start from a clean shell with `module purge`.

`FOAM_RUN` and `WM_PROJECT_USER_DIR` both resolve to
`$HOME/OpenFOAM/<username>-dev/`. Run cases on project scratch
(`/scratch/<project code>`) rather than using your home quota; see
[Storage](../storage.md).

Check the loaded source revision:

```bash
echo $WM_PROJECT_DIR
git -C $WM_PROJECT_DIR rev-parse HEAD
```

The revision should be `8a1017cb1563995b7ffec978001c211242cbb382`.

## Running a case under Slurm

The batch script must start with `#!/bin/bash -l` so the `module` command is
available. Always set `--time`; see [Time and memory defaults](../time-memory.md).
Launch the solver with `mpirun` inside the allocation. `srun --mpi=pmix` has not
been validated for this installation.

Set `numberOfSubdomains` in `system/decomposeParDict` to the same value as the
number of tasks requested. For multi-node jobs, use one of the multi-node partitions
listed in [Partitions and limits](../partitions-limits.md).

Template (replace each placeholder in angle brackets with a value for your job):

```bash
#!/bin/bash -l
#SBATCH --job-name=<name>
#SBATCH --partition=<partition>
#SBATCH --nodes=<N>
#SBATCH --ntasks=<total tasks>
#SBATCH --time=<HH:MM:SS>
module load openfoam/dev-8a1017cb1
cd /scratch/<project code>/<case>
blockMesh
decomposePar -force
mpirun -np $SLURM_NTASKS interFoam -parallel
reconstructPar
```

The workflow has been verified on a damBreak and a cavity test case: `interFoam`
completed on 4 MPI ranks across 2 nodes with `mpirun` exit code 0, and `icoFoam`
ran serially.

## Comparing with a laptop or Windows run

Even when both installations use the same source commit, results may agree only
within numerical tolerance, not bit for bit, because the compiler, MPI, domain
decomposition, and floating-point operation order differ.

Compare integral quantities and residual trends. Run the same case once in serial
and once in parallel to see the spread. Check the other installation's precision and
label size; this build uses double precision and 32-bit labels.

## Limitations

Compiling your own solvers or libraries with `wmake` on the cluster is **not yet
tested**. Contact [Support](../support.md) before trying it.

This is a legacy snapshot with no add-ons, no security or bug-fix updates, and no
GPU support. No OpenFOAM installation test utility is shipped in this version.

## Troubleshooting

- **Cannot load module because other module(s) are loaded:** unload the other MPI
  module or start from a clean shell with `module purge`.
- **`module: command not found` in a batch job:** make sure the first line is
  `#!/bin/bash -l`.
- **A parallel run fails at start:** check that `numberOfSubdomains` equals the
  number of tasks requested.

## Support

See the [Support](../support.md) page.
