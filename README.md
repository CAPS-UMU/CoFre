# CoFre: HPCA'27 artifact

Simulation infrastructure of the CoFre paper (HPCA'27, paper #53), built on
ChampSim (original README in [README_ChampSim.md](README_ChampSim.md)).

## Quick start

```bash
git clone https://github.com/CAPS-UMU/CoFre.git
cd CoFre
./run.sh basic
```

This builds the simulator, downloads the traces, runs every simulation and
writes the figures to `results/figures/`. Everything runs inside a container:
Apptainer if it is installed, otherwise Docker (Ubuntu 24.04; add
`DOCKER_BASE=debian` for Debian trixie-slim).

**If you set nothing, `run.sh` uses all the CPUs of the machine.** To use
fewer, add `JOBS`, e.g. `./run.sh basic JOBS=12`. With 12 jobs, `basic` takes
about 40 hours; slower machines need more time. If the run is interrupted, run
the same command again: finished simulations are skipped.

## Modes

| Mode       | Figures              | Simulations |
|------------|----------------------|------------:|
| `basic`    | 6                    |       6,280 |
| `extended` | 6, 9 and 13          |      10,205 |
| `full`     | 6, 9, 10, 12 and 13  |      52,595 |

`full` is meant for a [SLURM cluster](#on-a-slurm-cluster). Each of the 785
traces is simulated with a 10M-instruction warmup followed by at most 90M
instructions.

| Figure  | What it shows |
|---------|---------------|
| Fig. 6  | CoFre against other BTB replacement policies (512x3 L1 BTB / 512x15 L2 BTB) |
| Fig. 9  | Ablation of CoFre (same BTB) |
| Fig. 10 | Speedup over LRU versus storage overhead (same BTB) |
| Fig. 12 | The policies of Fig. 6 on the BTB configurations C1-C5 of Table II |
| Fig. 13 | CoFre against Thermometer (same BTB) |

## Requirements

- Linux x86-64 with Apptainer or Docker.
- To use Docker, your user must be in the `docker` group. If it is not, add it:

  ```bash
  sudo usermod -aG docker $USER
  newgrp docker   # apply it to this terminal; log out and back in for the others
  ```

- Disk: about 17 GB while the traces are downloaded and extracted (8.1 GB
  afterwards), plus the image (0.24 GB with Apptainer, 0.72 GB with Docker) and
  less than 1 GB of results.
- Memory: less than 1 GB per simulation running in parallel.

## On a SLURM cluster

Apptainer must be on the `PATH` of the login node, and your machine needs
`sshfs`: the traces are downloaded from your machine, so the cluster needs no
internet access.

```bash
# 1. On the login node: clone the repository in a directory shared with the
#    compute nodes
git clone https://github.com/CAPS-UMU/CoFre.git

# 2. On your machine: mount that directory and download the traces into it
#    (about 25 minutes)
mkdir -p ~/cluster
sshfs USER@CLUSTER:PATH/TO/CoFre ~/cluster
~/cluster/fetch_traces.sh
fusermount -u ~/cluster

# 3. On the login node: submit the jobs
cd CoFre
./run.sh full slurm
squeue -u $USER
```

Step 3 submits a build job, a job array of 785 simulation tasks (one per trace,
each running every configuration on its trace) and a report job that writes
the figures. Logs are in `results/slurm/`. Add `sbatch` options such as
`--partition` at the end of the command if your cluster needs them. If a
simulation task fails, cancel the pending report job (`scancel JOBID`) and run
step 3 again: only the unfinished simulations run again.

With 300 tasks in parallel, `full` takes about 70 hours; the slowest trace alone
takes about 35 hours. If the report job says that some simulations are not
finished, wait until all the tasks end and run `./run.sh full --step report`.

## Results

`results/figures/figN.pdf` has every plot of Fig. N, and `results/figures/figN/`
has each plot separately with `values.csv`, the plotted values. Speedup is the
harmonic mean IPC of a policy over that of LRU with the same BTB, minus one.
The ChampSim outputs are in `results/output/`; to plot the figures again from
them, run `./run.sh MODE --step report`.

## Origin of the traces

The 785 traces are server traces from the first Championship Value Prediction
(CVP-1), converted to ChampSim with the converter of *Rebasing
Microarchitectural Research with Industry Traces* (IISWC 2023)
([10.5281/zenodo.10199624](https://doi.org/10.5281/zenodo.10199624),
[10.5281/zenodo.8269409](https://doi.org/10.5281/zenodo.8269409)).
