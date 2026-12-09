---
tags: [acc, storage]
---

# Storage

*Last verified: 2026-12-09*

!!! warning "This is a computing system, not a storage platform"
    Upload the input data you need, and only data that has been approved through the data
    classification process. Run your jobs, then download your results and keep them on your own
    storage. There is **no backup and no restore**: keeping your data safe is your responsibility.

## Summary

The table below lists the storage you can use. The first two are shared and visible on all nodes. The third is node-local and exists only while your job runs.

| Path | What it is | Size | Quota | Notes |
|---|---|---|---|---|
| `/shared/home/<username>` (`$HOME`) | Persistent shared network storage, visible on all nodes | 1 TB | 50 GB per user | No backup. Survives jobs and node deallocation. Can be increased on request, subject to RCCG approval and a solid justification. |
| `/scratch` | Persistent shared Lustre filesystem for high-throughput, low-latency job data, visible on all nodes | 4 TB | 350 GB per group | No backup. Not a substitute for `$HOME`. No automatic cleanup at the moment. |
| `/tmp` (on compute nodes only) | Node-local NVMe disk for fast temporary I/O | about 2 TB per node, shared by jobs on that node | None | **Temporary.** Not shared between nodes. Lost when the node shuts down. Copy results out before your job ends. See [Compute-job local scratch](#compute-job-local-scratch). |

## Where to put things

- Keep your programs, input files and job scripts in your home directory or in `/scratch`.
  They are visible from every node.
- Use `/scratch` specifically for large temporary input, intermediate files or files that are shared among your project group.

## Compute-job local scratch

!!! warning "`/tmp` in a compute job is not the login node's `/tmp`"
    Use this scratch only from a job running on a compute node. On compute nodes, `/tmp` is a bind mount of that node's local NVMe directory, `/nvme/tmp`. The `/tmp` you see in a shell on the login/scheduler node belongs to the login node's own local storage. It is separate: it is not the compute-node NVMe, and files there are not the files your compute job sees.

Use `/tmp` inside the allocated compute node for high-I/O temporary work, checkpoints, and intermediate results. Create a private working directory, stage inputs from `$HOME` or `/scratch`, run the application there, and copy results you want to keep back to shared storage before the job ends:

```bash
work=$(mktemp -d "/tmp/${USER}.${SLURM_JOB_ID}.XXXXXX")
trap 'rm -rf -- "$work"' EXIT

cp "$SLURM_SUBMIT_DIR/input.dat" "$work/"
cd "$work"
# Run the application here, then copy needed results to /scratch or $HOME.
```

This is node-local scratch, not a private Slurm filesystem: jobs and users on the same compute node share the top-level directory. Its `1777` sticky-bit permissions protect entries from deletion or renaming by other users, but use a private subdirectory and restrictive permissions for your files. There is no quota or automatic cleanup at job end. Each compute node has its own `/tmp`, so files are not shared between nodes. Copy results to `/shared` or `/scratch` before the job ends or the node is deallocated; data on NVMe is ephemeral. See [Copy your results before the job ends](#copy-your-results-before-the-job-ends) for the final-copy pattern.

### Copy your results before the job ends

!!! warning "Copy before the job ends"
    Do the final copy inside the job script, as its last step. The node stays allocated until your script exits. Do not start the copy in the background (`&` or `nohup`) and let the script exit: when the job ends, Slurm kills all of the job's processes, including your transfer.

    After the job ends, nothing can be recovered. You cannot log in to the node, and files in `/tmp` are deleted when it shuts down. Idle compute nodes shut down automatically a few minutes after their last job finishes; shutdown does not wait for a transfer.

- Set `--time` to cover the run plus the copy. For example, a 30-minute copy needs 30 minutes added.
- Copy time counts against your project's CPU-hour allocation for all cores your job holds. For large or slow copies, write directly to `/scratch` or `tar` / compress first. Use `/tmp` only for files that benefit from fast local I/O.
- When possible, write output directly to `/scratch/<project>` and use `/tmp` only for temporary files. Then no final copy is needed.
- Do not rely on a follow-up or dependent job landing on the same node. The node may already be gone, along with its data.

**Full pattern**

```bash
#!/bin/bash
#SBATCH --time=04:30:00                 # run time + copy time
#SBATCH --signal=B:USR1@1800            # warn 30 min before the time limit

work=$(mktemp -d "/tmp/${USER}.${SLURM_JOB_ID}.XXXXXX")
chmod 700 "$work"
dest="/scratch/<project>/results/${SLURM_JOB_ID}"   # or a directory in $HOME
mkdir -p "$dest"

save() { rsync -a "$work"/results/ "$dest"/; }
cleanup() { rm -rf -- "$work"; }
trap 'save; cleanup; exit 1' USR1       # time limit about to be reached
trap cleanup EXIT

cp "$SLURM_SUBMIT_DIR/input.dat" "$work/"
cd "$work"

./my_app &                              # run in background so the trap can fire
wait $!

save                                    # normal end: copy while the job still holds the node
```

The app runs in the background because Bash runs a trap only after a foreground command finishes; `wait` lets the trap fire while it runs.

Replace `<project>` with your project's code.

## Check your quota usage

```bash
du -xhd1 "$HOME" | sort -h
```

If your home directory is full, remove or archive data, or ask your administrator for a
quota review.

## If storage is missing

If `/shared` or `/scratch` is not mounted (`findmnt` shows nothing), stop the job and
contact an administrator. Do not write large data to the node OS disk as a workaround.
