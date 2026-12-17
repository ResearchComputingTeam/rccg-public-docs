---
tags:
  - containers
  - apptainer
  - slurm
---

# Containers on the ACC cluster

The ACC cluster runs containers with [Apptainer](https://apptainer.org) (currently version 1.5.3). Apptainer is installed on the login node and on all compute nodes. You do not need administrator rights, and you do not need Docker: Apptainer runs Docker and OCI images directly.

For the general concepts, see [Containers](../../containers/overview.md). Only use images that meet the [image policy](../../containers/image-policy.md).

!!! warning "Run pulls, builds and containers in a batch job"
    Do not pull or build images on the login node. Converting an image uses a lot of CPU and temporary disk space, and the login node is shared and has limited local space. Submit a job instead; the compute nodes have a large node-local `/tmp`.

## Files and storage

| What | Where | Notes |
|---|---|---|
| Image files (`.sif`) | The directory you pull or build into, normally in your home directory | Counts against your home quota |
| Downloaded layers (cache) | `~/.apptainer` | Counts against your home quota |
| Temporary build files | `/tmp` on the compute node | Node-local, removed when the job ends |

Your home directory has a limited quota (see [Storage](../storage.md)). Images can get large, so check your usage from time to time. If you need more space or better performance for your images, contact [support](../support.md) to request a project folder on `/scratch`. `/scratch` has no backup.

Images downloaded from a registry can be fetched again, but images you build yourself should be kept elsewhere as well, together with their definition file.

### Managing the cache

```bash
apptainer cache list          # show what is cached and how much space it uses
apptainer cache clean         # remove cached layers
```

Once you have a project folder on `/scratch`, you can move the cache there by setting this before you pull or build:

```bash
export APPTAINER_CACHEDIR=<your-project-folder>/apptainer-cache
```

## Run a container in a job

Set `--time`, and request cores and memory as described in [Time and memory](../time-memory.md).

```bash
#!/bin/bash
#SBATCH --job-name=container-test
#SBATCH --ntasks=1
#SBATCH --time=00:10:00
#SBATCH --output=container-test-%j.out

apptainer exec docker://alpine:3.20 cat /etc/os-release
```

Submit it with `sbatch container-test.sh`. The image is downloaded on first use and stored in the cache.

### Download an image once, run it many times

Downloading from a registry in every job is slow and can hit the registry's download limits. Pull the image to a `.sif` file once, in a job:

```bash
apptainer pull alpine.sif docker://alpine:3.20
```

Then use the file in your jobs:

```bash
apptainer exec alpine.sif cat /etc/os-release     # run one command
apptainer run alpine.sif                          # run the image's default action
```

### Files and directories inside the container

These are available inside the container with the same path as outside, with no extra options:

- your home directory
- `/scratch`
- `/tmp` (the node-local `/tmp` of the compute node)

To make a directory available at a different path inside the container, use `--bind source:destination`:

```bash
apptainer exec --bind $HOME/input:/data alpine.sif ls /data
```

Your environment variables are passed into the container. Add `--cleanenv` to start the container with a clean environment.

### Several tasks

`srun` starts the container command once per task:

```bash
#!/bin/bash
#SBATCH --ntasks=4
#SBATCH --time=00:10:00

srun apptainer exec alpine.sif hostname
```

## Build an image in a job

Write a definition file as described in [Building images](../../containers/building-images.md), then build it in a job. The `--fakeroot` option is enabled for all accounts.

```bash
#!/bin/bash
#SBATCH --job-name=build-image
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=16G
#SBATCH --time=01:00:00
#SBATCH --output=build-image-%j.out

apptainer build --fakeroot python.sif python.def
```

Large base images or many packages need more time and memory.

## Registries

Docker Hub, GitHub Container Registry (`ghcr.io`), Quay (`quay.io`) and NVIDIA NGC (`nvcr.io`) are reachable from the cluster.

## Troubleshooting

**`Could not write info to setgroups: Permission denied` during a build**
:   The `--fakeroot` option is not set up for your account. Contact [support](../support.md).

**`toomanyrequests` when pulling from Docker Hub**
:   Docker Hub limits anonymous downloads. Pull once to a `.sif` file as shown above and reuse it. If the error persists, retry later or contact [support](../support.md).

**`No space left on device` or disk quota errors**
:   Images and the cache count against your home quota. Run `apptainer cache clean` and delete `.sif` files you no longer need. If you need more space, contact [support](../support.md) to request a project folder on `/scratch`.

**A path is not found inside the container**
:   Only your home directory, `/scratch` and `/tmp` are available by default. Add other directories with `--bind`.

**The build is killed or runs out of memory**
:   Request more memory with `--mem` and more time with `--time`.

*Last verified: 2026-10-12*

## E4S 25.11 HPC-X container environment (experimental)

The `e4s/25.11` module exposes the E4S 25.11 HPC-X container environment (experimental). It uses Apptainer, with Spack activating individual packages inside the container. The instructions below apply to this HPC-X-enabled environment; do not assume they apply to another image variant.

### Load the environment and list packages

Load the environment module before using the `e4s` helper:

```bash
module purge
module avail e4s
module load e4s/25.11
```

`module avail e4s` displays available E4S environment modules. Loading `e4s/25.11` adds the `e4s` helper to your `PATH`; the helper is not available before loading the module. Do not load individual scientific packages as separate host modules: the helper activates packages inside the container.

List package names and versions available in the image:

```bash
e4s list
```

Availability does not mean validation. Check the package validation table below before choosing software. Use the package identifiers shown by `e4s list` with the helper; identifiers may differ from upstream naming conventions. Examples include `lammps`, `gromacs`, and `quantum-espresso`.

### Run a command through E4S

The helper interface is:

```text
e4s run PKG[,PKG...] CMD [ARGS...]
e4s shell [PKG[,PKG...]]
```

`PKG` is an E4S package identifier, `CMD` is the executable inside the container, and `ARGS` are passed to that executable. You can provide multiple comma-separated package identifiers. The helper activates the requested Spack package inside the container, then runs the command. These examples show how to invoke software; they are not complete scientific calculations:

```bash
e4s run lammps lmp -h
e4s run gromacs gmx_mpi -version
e4s run quantum-espresso pw.x -help
```

For an interactive interface, use `e4s shell` or select packages with `e4s shell PKG[,PKG...]` 
Example:
```bash
e4s shell lammps
Loading Spack package: lammps (/ny7kudksort6mifqk37issbo2mjqwtf5)
E4S HPC-X 25.11 environment
Loaded packages: lammps
Apptainer>
Apptainer> lmp -help
```

### Use E4S in a Slurm job

Run computational workloads through the RCCG Slurm scheduler, and load the E4S module in the job environment before invoking `e4s run`. This minimal integration pattern is illustrative, not a fully validated job script:

```bash
#!/bin/bash
#SBATCH --job-name=e4s-test
#SBATCH --time=00:10:00
#SBATCH --ntasks=1

module purge
module load e4s/25.11

e4s run gromacs gmx_mpi -version
```

See [Submitting jobs](../submitting-jobs.md) for partition, account, memory, and node settings. This example does not validate MPI scaling, multi-node execution, or RDMA.

### Package validation

The `e4s-cpu-hpcx-25.11` image was checked with Apptainer 1.5.3 using lightweight command, version, help, and startup tests. The table records the result for each package with execution evidence. It describes these package versions in this image only; presence in the image does not by itself mean a package has been validated.

**PASS** means the specific tested command or interface responded as expected. You can try the package, but test your own workflow. **PARTIAL** means startup occurred but the application operation did not complete. **CHECK** is inconclusive and should be clarified with RCCG before relying on the package. **FAIL** means the tested command failed in this image; do not rely on that tested path as-is. These results do not establish scientific correctness, performance, GPU execution, multi-node MPI/RDMA, or production suitability.

| Package | Version | Status | What the result means |
|---|---:|---|---|
| CP2K | 2025.2 | **FAIL** | `cp2k.psmp --version` terminated with SIGILL (exit 132). Do not rely on CP2K in this image as-is; the evidence does not establish the underlying cause. |
| GROMACS | 2025.3 | **PASS** | The corrected `gmx_mpi --version` invocation succeeded. Try your own workload before relying on it. |
| Quantum ESPRESSO | 7.5 | **PASS** | `pw.x` started and initialized MPI, then stopped because no `&control` input was supplied. Startup only; no calculation was run. |
| LAMMPS | 20250722 | **PASS** | `lmp -help` succeeded. Try your own workload before relying on it. |
| HDF5 | 1.14.6 | **PASS** | `h5dump --version` succeeded. This checks the utility response, not an application workflow. |
| Open MPI | 5.0.8 | **PASS** | `ompi_info --version` succeeded; no multi-node MPI test was performed. |
| MPICH | 4.3.1 | **PASS** | `mpichversion` succeeded; no multi-node MPI test was performed. |
| OpenFOAM | 2412 | **PASS** | `foamEtcFile -help` succeeded. Try your case before relying on it. |
| NCO | 5.3.4 | **PASS** | `ncks --version` succeeded. |
| netCDF-Fortran | 4.6.2 | **PASS** | `nf-config --version` succeeded. |
| SWIG | 4.0.2-fortran | **PASS** | `swig -version` succeeded. |
| Chapel | 2.6.0 | **PASS** | `chpl --version` succeeded. |
| Charliecloud | 0.40 | **PASS** | `ch-run --version` succeeded. |
| FPM | 0.10.0 | **PASS** | `fpm --version` succeeded. |
| Darshan-util | 3.4.7 | **PASS** | `darshan-parser --help` printed usage; `--version` was unsupported. |
| PAPI | 7.2.0 | **PASS** | PASS was reported, but the exact command and output were not retained. |
| HPCToolkit | 2025.0.1 | **PASS** | PASS was reported, but the exact command and output were not retained. |
| ExaGO | 1.6.0 | **PASS** | Both `opflow -h` and `pflow -h` succeeded. Try your own workflow before relying on it. |
| preCICE | 3.3.0 | **PASS** | `precice-version` reported version and build capabilities. |
| PLUMED | 2.9.2 | **CHECK** | `plumed --version` was unsupported; a successful alternative invocation was not confirmed. Contact RCCG before relying on it. |
| WarpX | 25.04 | **PARTIAL** | Runtime initialized, but execution stopped because `geometry.prob_lo` was absent. Supply suitable application input and test further. |
| Xyce | 7.10.0 | **CHECK** | `Xyce -help` was invalid; successful `-h` or `-v` checks were not retained. Contact RCCG before relying on it. |
| Laghos | 3.1 | **PASS** | `laghos -h` printed usage despite exit code 1; no application workload was run. |
| Nek5000 | 19.0 | **CHECK** | `nekconfig -h` reported missing `core/makenek.inc`. This may indicate a packaging issue, but the evidence is inconclusive. Contact RCCG. |
| Nekbone | 17.0 | **CHECK** | `nekpmpi -h` passed the argument to shell utilities; this invocation does not establish a package failure. Contact RCCG before relying on it. |
| py-cinemasci | 1.7.0 | **FAIL** | A circular import prevented `cisconvert --help` from starting. Do not rely on this tested CLI path in the image as-is. |
| py-jupyterhub | 1.4.1 | **FAIL** | `jupyterhub --version` hit an observed Alembic/SQLAlchemy incompatibility. Do not rely on this tested CLI path in the image as-is. |
| ReMPI | 1.1.0 | **PASS** | `rempi --help` succeeded. This does not validate multi-node use. |
| SCR | 3.1.0 | **PASS** | `scr_index --help` printed usage despite exit code 1; no application workflow was tested. |
| STC | 0.9.0 | **PASS** | `stc -h` succeeded. |
| SZ3 | 3.2.0 | **PASS** | `sz3_smoke_test` completed successfully. |
| Tasmanian | 8.1 | **PASS** | `tasgrid -help` succeeded. |
| TAU | 2.35 | **PASS** | `opari --help` printed usage despite exit code 1. |
| openPMD-api | 0.16.1 | **PASS** | `openpmd-ls --help` printed usage; no openPMD data series was read. |
| Parallel-netCDF | 1.14.1 | **PASS** | `pnetcdf_version` reported version and MPICH configuration; no parallel I/O was tested. |

The register contains 35 packages with execution evidence: 27 PASS, 1 PARTIAL, 4 CHECK, and 3 FAIL. The source evidence does not include named package rows for SKIP or TODO, so none are inferred here. Do not treat this execution-only list as a complete image inventory. For help interpreting a result or planning a workload test, contact [RCCG support](../support.md).
