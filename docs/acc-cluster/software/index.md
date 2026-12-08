---
tags:
  - software
  - researcher
---

# Software — Overview

The ACC cluster provides software through Lmod environment modules. Application and
library modules are built with Spack; Python environments are also available through
Conda. Use the pages below to find the right module and job example.

## Find and load software

Start by searching the available modules. Use the exact module name and version shown
by Lmod, then load it in your interactive shell or batch script:

```bash
module avail
module spider gromacs
module load gromacs/2024.1-gcc-13.3.0
module list
```

See [Modules](modules.md) for more commands, module naming, and batch-script use.

## Software guides

- [Python and Conda](conda.md): ready-made Python 3.12 environments and how to make
  a personal copy.
- [R](r.md): run R analyses and install personal R packages in batch jobs.
- [Genomics and bioinformatics tools](bioinformatics.md): use the centrally available
  population-genetics and variant-analysis tools.
- [Compilers and libraries](libraries.md): available scientific libraries, including
  OpenBLAS, ScaLAPACK, HDF5, and NetCDF.
- [MPI](mpi.md): available MPI stacks, compiling and launching MPI programs, and
  Intel MPI over InfiniBand.
- [GROMACS](gromacs.md), [LAMMPS](lammps.md), and [CP2K](cp2k.md): installed versions,
  module names, and Slurm job examples.
- [OpenFOAM (legacy)](openfoam-legacy.md): a frozen OpenFOAM-in-Box 20.09v2 source
  snapshot for reproducing older cases and comparing results.
- [Containers on the ACC cluster](containers.md): running and building Apptainer
  images in batch jobs, image storage, and troubleshooting.
- For running weather simulations with WRF and preparing their input data with WPS on the ACC cluster, see the [WRF/WPS guide](wrf.md).

Application modules load their required dependencies. For example, the GROMACS,
LAMMPS, and CP2K modules load Open MPI 5.0.3 automatically. You do not need to load
another MPI module to run those applications.

## Python environments

The `datascience-conda-env/2026.09` and `ml-cpu-conda-env/2026.09` modules provide
read-only environments that you can load directly. To install packages or customize
an environment, load `conda/2026.03` and clone a provided environment into your home
directory. See [Python and Conda](conda.md) for commands and package details.

Keep input files in your home directory or `/scratch` when running jobs. For help
with submitting jobs and cluster resources, see [Submitting jobs](../submitting-jobs.md)
and [Storage](../storage.md).

## Population genetics and variant analysis

| Software | Version | Module | Purpose | Guide |
|---|---:|---|---|---|
| R | 4.4.0 | `r` | Statistical computing and graphics | [R](r.md) |
| PLINK | 1.9 (`PLINK v1.90b6.27`) | `plink` | Population-genetics analysis and genotype data conversion | [Genomics and bioinformatics tools](bioinformatics.md) |
| SAMtools | 1.19.2 | `samtools` | Read, sort, and index sequence alignment files | [Genomics and bioinformatics tools](bioinformatics.md) |
| BCFtools | 1.19 | `bcftools` | Inspect, filter, and query variant call files | [Genomics and bioinformatics tools](bioinformatics.md) |
| HTSlib | 1.19.1 | `htslib` | Read and write high-throughput sequencing formats; includes `bgzip` and `tabix` | [Genomics and bioinformatics tools](bioinformatics.md) |
| VCFtools | 0.1.16 | `vcftools` | Filter and summarize VCF files | [Genomics and bioinformatics tools](bioinformatics.md) |
