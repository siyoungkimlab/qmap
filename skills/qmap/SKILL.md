---
name: qmap
description: Submit, monitor, speed up and repair batch jobs on MSKCC Lilac (LSF) with the user's qmap tool (~/qmap on lilac). Use when writing or editing a qmap job file (#!/usr/bin/env qmap, `!` lines, #Lilac_* templates), submitting array jobs, checking job progress or ETA, figuring out why jobs are pending or slow, getting more jobs to run at once, or rerunning failed or killed tasks on lilac.
---

# qmap on Lilac

qmap lives on lilac at `~/qmap` (`bin/qmap`, `templates/*.args`, `README.md`,
and this skill in `skills/qmap/`).

- On lilac itself (hostname `lilac-*`), run the commands directly. If `bjobs` is
  not found, run `source /etc/profile` first.
- From another machine (e.g. the user's laptop), wrap them:
  `ssh -o BatchMode=yes lilac 'source /etc/profile >/dev/null 2>&1; ...'`.
- Don't edit the boonza source (`~/boonza`); that is done in another session.

## Job files

```python
#!/usr/bin/env qmap
#Lilac_CPU_6h            # a bare #Name is a template; key=value lines come after it
#mem=8                   # GB per slot (LSF rusage[mem]), so 8 cores x 8 = 64 GB
#name=myjob
#logdir=logs
#conda=boonza
#concurrency=200         # the array's %N: how many tasks may run at once

for x in items:
    ! cmd1 ${x}          # every `!` in one loop iteration becomes ONE task, joined with &&
    ! cmd2 ${x}          # so cmd2 is skipped if cmd1 fails
```

- The Python runs on the login node to build the task list; `${var}` is filled in from Python and shell-quoted.
- `./job.py --dry-run` prints the `#BSUB` header and the tasks without submitting anything. Run it before every submission.
- `./job.py` submits. The task list is frozen in `.qmap/<name>-<timestamp>/inputs.txt`, where line i is task i, plus `job.sh` and `jobid`. Editing the .py afterwards does not change a submitted job.
- Header keys: scheduler, queue, time, cores, gpu, mem, constraint, concurrency, dependency, bundle, repeat, conda, module, name, logdir, export, setup, directive. An unknown key stops the run.
- `--bundle N` packs N inputs into each task, for many short inputs. `--dependency ok:ID|any:ID` chains jobs.
- Check before resubmitting: qmap does not prevent duplicates. Two submissions of the same file mean every system runs twice, writing into the same folders.

## Templates (`qmap templates`, `qmap show NAME`)

| Template | Queue | What it's for |
|---|---|---|
| `Lilac_1GPU_4h` | gpuqueue, 8 cores, 1 GPU, 4 h | MD on any free card except A100/V100 — those are exclusive, see §2; add `--constraint` to include them |
| `Lilac_A100_1GPU_4h` | gpuqueue, 12 cores, A100, 4 h | MD on A100 hosts |
| `Lilac_CPU_6h` | cpuqueue, 8 cores, 6 h | analysis without a GPU, on regular hosts |
| `Lilac_A100_CPU_6h` | cpuqueue, 8 cores, A100 hosts, 6 h | analysis without a GPU, on the often-idle A100 hosts |

## How Lilac schedules (why jobs pend while GPUs sit idle)

1. **Keep walltime at or under 350 min — ask `#time=350m`, never `359m` or `6h`.** Lab-owned host pools (Pavletich lj/ll04/ln07-10, Pe'er ll01-03, Quaid ly, ...) lend their idle hosts only to jobs under `DURATION[360]` (`bresources -g -l`), and **the enforced edge is 10 min below the number that config line prints: measured 2026-12-03, `-W 5:50` (350) is lent, `-W 5:51` (351) is refused, and so are 355 and 359.** Anything over 350 silently costs you ~20 A100 hosts (`lj01`-`lj10`, `lk01`-`lk02`, `ll01`-`ll05`, `ll07`, ~80 GPUs). `#time=48h` locks you out entirely.

   **The pending reason does not mention walltime, so do not trust it.** At `-W 5:59` it read `Affinity resource requirement cannot be met because there are not enough processor units ... 12 hosts`, which sends you to `-n`, host cores, `blimits`, `busers` and `brsvs` — all dead ends, because those hosts were `ok`, healthy, with 0 jobs and 112-128 free slots. The tell is that **the same job with a short `-W` starts on them instantly.** Bisect the edge with the real `-n`/`-R`/`-gpu` shape and a trivial payload instead of reading a number:

   ```bash
   for w in 5:00 5:50 5:51 5:59; do
     bsub -n 12 -q gpuqueue -R "select[A100] span[hosts=1]" \
       -gpu "num=1:mode=exclusive_process" -W $w -m "lj01 ll01" \
       -o /dev/null "hostname; sleep 5"
   done
   ```

   Count idle GPUs before blaming the cluster (`bhosts -gpu -w`, A100 rows at `NJOBS 0`): a round running count beside dozens of idle GPUs means a policy is excluding you. Measured 2026-12-03 (CAMK2 Boltz-2 library, job 146500): 289 tasks at `-W 5:59` pinned at exactly 50 running for 10 min with 80 A100 GPUs idle; `bmod -W 5:50` reached 114 running on 31 hosts in 45 s. The earlier 2026-11-04 measurement on the same pools put the edge at 359, so re-measure rather than carrying a number forward.

   Keep any comment on its own line above `#time=`, or it is appended to the `#BSUB -W` line and LSF rejects the job. The loan takes a few minutes to appear, so don't judge it after 90 s — confirm by reading a running task's own `RUNLIMIT` (`bjobs -l "JOB[i]"`).
2. **A100 and V100 hosts are exclusive.** `lsf.cluster.lila` lists them as `(gpu !A100)` and `(!V100)`, and `lshosts -l lj01` shows the same: the leading `!` means LSF sends a job there only if it explicitly asks for that resource, CPU-only jobs included. Plain templates never land on lj/ll/lc/lz/lk/ld/lv. Use the A100 templates, or name the cards you will accept with `--constraint 'select[A100||A40]'` (no spaces).

   This is quiet and expensive, so measure rather than assume a card mix. Measured 2026-12-03 (CAMK2 SIRAH library, job 146538) on `Lilac_1GPU_4h`: 57 tasks sat on Quadro, A40 and 2080 Ti hosts while **137 A100 GPUs were completely idle** (40/40 at 40 GB, 97/107 at 80 GB); `bmod -R "select[A100||A40] span[hosts=1]" 146538` reached 178 running on A100 and A40 in 90 s, nothing killed. Count idle GPUs per model with `bhosts -gpu -w` (`NJOBS == 0`) before believing a low concurrency is the cluster being busy -- and note the pending reason blames processor units here too, exactly as it does for the walltime bound.
3. **There are no CPU-only nodes.** `cpuqueue` uses the free cores of the GPU hosts. Analysis that needs no GPU (boonza sites/sitemap/solute) should go to cpuqueue so it doesn't hold GPUs.
4. **Per-host-group slot limits** (`limit1107` = 56, `limit1103` = 112, ...) and the array's own `%N` concurrency also cap how many tasks run at once.
5. **`boonza md` initialises CUDA even when its run is already finished.** A rerun of a whole pipeline (swim → md → ...) therefore needs a GPU. For analysis-only reruns, write a job file without swim/md.

To get many tasks running, split the work: part on regular hosts (`Lilac_CPU_6h`) and part on A100 hosts (`Lilac_A100_CPU_6h`). Or move pending tasks over with `bmod` (below). On 2026-10-11 this took fpocket200 from 48 tasks running at once to about 300.

## Monitoring

```bash
bjobs -A JOBID                     # one-line array summary: PEND DONE RUN EXIT
bjobs -noheader -o "jobindex stat run_time exec_host" JOBID
bjobs -p3 "JOBID[i]"               # pending reason broken down by host: the key diagnostic
bjobs -l -p3 "JOBID[i]"            # same, with host names
bjobs -l "JOBID[i]" | grep -E "MAX MEM|TERM_|Exited"   # memory use and why a task died
busers -w $USER; bqueues -w; bhosts -gpu -w             # load overall
```

- **ETA:** measure the time per task from finished tasks (`run_time` of DONE ones, or output file mtimes per step), then remaining ≈ pending × mean ÷ running at once, plus the slowest task.
- `TERM_MEMLIMIT` means the task ran out of memory. The usual cause in boonza is `sitemap traj` without `--jobs N`: it defaults to `os.cpu_count() - 2`, which counts the whole node (80-128 cores), not your slots. Always pass `--jobs` equal to the core count.
- LSF writes the `.out` log only when a task ends. For tasks still running, look at the output files themselves.

## Changing jobs in place (no resubmission)

```bash
bmod -W 5:50 JOBID                                   # walltime of the PENDING tasks (unlocks the loaner pools; 351+ does NOT)
bmod -R "select[A100] span[hosts=1] rusage[mem=8]" "JOBID[a-b]"   # move pending tasks to A100 hosts
                                                     # (-R replaces the whole string: keep span and rusage)
bmod -J "%400" JOBID                                 # raise the array's concurrency limit
```

`bmod` only affects tasks that haven't started; running tasks keep their old settings.

## Killing (this LSF has no `bkill -stat`)

```bash
bkill JOBID                                          # whole array
bkill "JOBID[5]"                                     # one task
bkill $(bjobs -noheader -o "jobid jobindex stat" JOBID | awk '$3=="PEND"{printf "\"%s[%s]\" ", $1, $2}' | xargs)   # pending tasks only
```

`bkill` may be blocked for Claude by the permission check. If so, hand the exact command to the user.

## Rerunning a subset safely

1. Save the state first: `bjobs -a -noheader -o "jobindex stat run_time" JOBID > .qmap/state.txt`.
2. Kill the tasks you are replacing.
3. Rebuild the list from what was actually killed (EXIT with run_time 0), not from an earlier pending list, because tasks start in the meantime. Map index → workdir through line i of `.qmap/<run>/inputs.txt`.
4. Check that none of those workdirs overlaps a task that is still running.
5. Have the new job file read that list, dry-run it, then submit once.

## Caches and restarts (boonza)

- `sitemap traj` writes `OUT/sites.pkl` only after all frames are done, atomically. A crash mid-frames leaves no cache and a rerun recomputes; a crash later reuses the cache.
- Use `--recompute` only when boonza's site-finding code or the trajectory has changed.
- MD resumes from `md/checkpoint.chk`. `md/status.json` `"outcome": "target_reached"` means the MD is finished.
