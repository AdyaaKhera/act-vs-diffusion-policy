# Insert HDMI: ACT vs. Diffusion Policy, with and without touch

We trained robot policies to plug an HDMI connector into a port, in simulation, on a Franka Panda arm with GelSight Mini touch sensors on its fingers. We compared two policy types, **ACT** and **Diffusion Policy**, each in two versions: one that only sees through a camera, and one that also feels through the touch sensors.

**In short:**

- **Diffusion Policy did best:** 27% success with touch, 20% with camera only.
- **ACT stayed low** in our simulator, at 2–9%, including the paper authors' own trained models.
- **Touch helped** for both policy types when we trained them ourselves.

![Success rates](media/success_rates.png)

---

## What the robot sees

| Input | What it is | Used by the policy? |
|---|---|---|
| Head camera | Front view of the gripper and the port | Yes (all policies) |
| Wrist camera | Close-up from the wrist | No, only recorded in the videos |
| Tactile L / R | Touch images from the two fingertip sensors. The black dots shift when the connector presses on the gel. | Yes, in the "vision + tactile" versions only |

![What the robot sees](media/robot_views.png)

Each policy gets about 600 moves to insert the connector. An attempt counts as a success only if the connector ends up seated in the port.

---

## Results

Every policy was tested on the **same 100 starting setups** (seeds 1000000–1000099), so the numbers are a fair comparison.

| Policy | Who trained it | Uses touch? | Success |
|---|---|---|---|
| **Diffusion Policy** (Hugging Face LeRobot) | us | yes | **27 / 100 (27%)** |
| **Diffusion Policy** (Hugging Face LeRobot) | us | no | **20 / 100 (20%)** |
| ACT + UniVTAC touch encoder | us | yes | 9 / 100 (9%) |
| ACT | us | no | 5 / 100 (5%) |
| ACT | paper authors (their released model) | no | 5 / 100 (5%) |
| ACT + UniVTAC touch encoder | paper authors (their released model) | yes | 2 / 100 (2%) |

### Compared with the paper

| | ACT, camera only | ACT + touch |
|---|---|---|
| UniVTAC paper, Table I | 15% | 28% |
| Paper authors testing their own released model (their logs) | 13% | 14% |
| The same released model tested in **our** simulator | 5% | 2% |
| Our own training, tested in our simulator | 5% | 9% |

The authors' own models drop from 13–14% to 2–5% when run in our simulator. **Our simulator setup makes the task harder than theirs did.** The gap to the paper is not caused by how we trained. Our own ACT does as well as theirs, or better, in the same simulator.

---

## Videos

### Same starting setup (seed 1000004), three policies

The connector and port start in exactly the same place for all three.

**Diffusion Policy, vision + tactile: success.** It plugs the connector in within about 70 moves.

![DP tactile success](media/seed1000004_dp_tactile_success.gif)

**Diffusion Policy, vision only: fails.** It uses all 600 moves without seating the connector. Shown at 10× speed.

![DP vision failed](media/seed1000004_dp_vision_failed.gif)

**ACT + touch: fails.** It also runs out of moves. Shown at 10× speed.

![ACT tactile failed](media/seed1000004_act_tactile_failed.gif)

### ACT can succeed, but slowly

**ACT + touch, seed 1000003: success**, but only after about 590 of its 600 moves. Shown at about 10× speed.

![ACT tactile success](media/seed1000003_act_tactile_success.gif)

Every attempt was recorded. The full set of 600 videos (`<seed>_success.mp4` / `<seed>_failed.mp4`) is kept with the run logs, not in this repo.

---

## What we learned

1. **Diffusion Policy is clearly better than ACT on this task**: 20–27% against 2–9% on the same 100 setups. When it succeeds, it is also much faster.
2. **Touch helps.** With touch, Diffusion Policy went from 20% to 27%, and our ACT from 5% to 9%. With this many attempts that gain is likely real but not yet certain. More test runs would confirm it.
3. **The paper's ACT numbers don't reproduce in our setup**, even with the authors' own models. Something differs between our simulator (Isaac Sim 5.1, with a few local fixes) and theirs. This needs finding before any ACT number can be compared to the paper.

---

## How each policy was trained

All policies learned from the **same 50 successful demonstrations** of the task, recorded in simulation with a scripted expert.

| | ACT (ours) | Diffusion Policy (ours) |
|---|---|---|
| Code | UniVTAC's ACT (`policy/ACT`) | Hugging Face LeRobot 0.4.4 (`policy/LeRobotDP`) |
| Camera image size | 256 × 256 | 128 × 128, randomly cropped to 116 × 116 |
| Touch input | UniVTAC's pretrained touch encoder | Touch images, each through its own image encoder |
| Batch size | 64 | 64 |
| Training length | 4,000 steps | 80,000 steps (camera only), 20,000 steps (with touch). About 7 hours each. |
| Robot state and action | 9 joint values (arm + both fingers) | 8 joint values (arm + gripper) |

**Notes**

- The touch version of Diffusion Policy trained for fewer steps, because each step is about 4× slower with three image inputs. It still did best.
- Diffusion Policy uses a smaller denoising network than LeRobot's default (`down_dims` 256/512/1024 instead of 512/1024/2048). The default didn't fit in GPU memory next to the simulator (8 GB card).
- Our ACT models were tested with the camera at 320 × 180, but trained on 480 × 270 images. This probably cost them a little. All other policies were tested at 480 × 270.
- 100 attempts per policy means each number is uncertain by roughly ±5–9 points.

---

## Setup used

- **Simulator:** UniVTAC on Isaac Sim 5.1 (Isaac Lab, TacEx, UIPC soft-body gel), GelSight Mini sensors with the Taxim renderer
- **Robot:** Franka Panda with a parallel gripper
- **Computer:** a single NVIDIA RTX 5060 (8 GB) and 15 GB of RAM
- **Paper:** [UniVTAC, arXiv 2602.10093](https://arxiv.org/abs/2602.10093). Code: [github.com/univtac/UniVTAC](https://github.com/univtac/UniVTAC)

---

## Run ACT and Diffusion Policy on your own task

These steps are for a UniVTAC checkout that has our additions in it: `policy/LeRobotDP/` (the LeRobot Diffusion Policy pipeline), `policy/ACT/run_evals.sh`, the two `*_9d_bs64.yml` ACT configs, and our simulator fixes. Those files are not part of this results page. The Diffusion Policy steps also need a separate Python environment with LeRobot, at `~/robotics/lerobot_env` or wherever `LEROBOT_ENV` points.

Run all commands from the repo root, `~/robotics/UniVTAC`. Replace `my_task` with your task's name. Use letters, numbers and underscores only.

### 1. Set up the shell

```bash
cd ~/robotics/UniVTAC
source ~/miniforge3/etc/profile.d/conda.sh && conda activate UniVTAC
```

### 2. Make your objects (skip if you reuse existing ones)

Model each object in Blender or CAD, in meters with Z up, and export it as `.obj`, `.stl`, `.fbx` or `.glb`. Then convert it to a simulation-ready USD file:

```bash
python scripts/convert.py --input assets/objects/ipt/MyObject.obj --output assets/objects/MyObject.usd --show
```

`--show` opens a 3D preview. Check that the mesh has no holes. The full guide is [docs/TaskCreation.md](https://github.com/univtac/UniVTAC/blob/main/docs/TaskCreation.md) in the UniVTAC repo.

### 3. Write the task

Copy an existing task as a starting point. `insert_HDMI` is a good template, because it already has the head camera the policies use.

```bash
cp envs/insert_HDMI.py envs/my_task.py
```

Edit `envs/my_task.py`:

| Part | What to write |
|---|---|
| `TaskCfg` | Keep a camera named `head` at width 480 / height 270. Both policies read this camera. |
| `create_actors` | Load your objects |
| `_reset_actors` | Randomize where they start |
| `pre_move` | Setup moves before recording (for example, grasp the object) |
| `_play_once` | The scripted expert that solves the task. These moves become the training demonstrations. |
| `check_success` | Return `True` when the task is done |
| `check_early_stop` | Optional: return `True` to end an attempt that has clearly failed |

### 4. Register the task

Add your task to `policy/task_settings.json`, inside the outer `{ }`:

```json
"my_task": { "camera_type": "head", "downsample": 1 },
```

Check that the file is still valid:

```bash
python -m json.tool policy/task_settings.json > /dev/null && echo OK
```

### 5. Test the scripted expert on 3 episodes

```bash
HEADLESS=1 bash collect_data.sh my_task demo 0 -1 -1 3
```

Arguments: task, config, GPU, start seed, max seed, number of successful episodes. Watch the videos in `data/my_task/demo/video/`. If the expert doesn't succeed, fix `_play_once` or `check_success` first.

### 6. Collect 50 demonstrations

```bash
rm -rf data/my_task/demo        # remove the 3 test episodes
HEADLESS=1 nohup setsid bash collect_data.sh my_task demo 0 -1 -1 50 > collect_my_task.log 2>&1 < /dev/null &
```

This keeps running even if you close VS Code or log out. It's finished when `data/my_task/demo/hdf5/` holds 50 files.

### 7. Prepare the data for training

```bash
cd policy/ACT && bash process_data.sh my_task demo 50 && cd ../..
```

This creates `policy/ACT/data/sim-my_task/demo-50/`. Diffusion Policy reads it too.

### 8. Train ACT, both versions

```bash
cd policy/ACT
nohup setsid bash -c "bash train.sh my_task demo 50 0 0 train_config_vision_9d_bs64 > train_my_task_vision.log 2>&1; \
                      bash train.sh my_task demo 50 0 0 train_config_tactile_pretrained_9d_bs64 > train_my_task_tactile.log 2>&1" < /dev/null &
cd ../..
```

Arguments: task, config, number of demos, seed, GPU, training config. The two models train one after the other. The camera-only version took about 35 minutes on insert_HDMI, and the touch version takes longer. They're saved in `policy/ACT/act_ckpt/act-my_task/demo-50/`.

### 9. Test ACT, 100 attempts per version

Start this after training has finished:

```bash
mkdir -p eval_result/ACT/my_task
TASK=my_task nohup setsid bash policy/ACT/run_evals.sh train_config_vision_9d_bs64 train_config_tactile_pretrained_9d_bs64 \
    >> eval_result/ACT/my_task/queue.log 2>&1 < /dev/null &
```

Expect about 3–13 hours per version. If the simulator crashes or freezes, the script restarts the run automatically.

### 10. Train and test Diffusion Policy, both versions

One command converts the data, trains both versions, and tests each on 100 attempts:

```bash
TASK=my_task nohup setsid bash policy/LeRobotDP/run_dp_pipeline.sh > policy/LeRobotDP/pipeline_my_task.log 2>&1 < /dev/null &
```

Training takes about 7 hours per version. To start this automatically after another job, such as the ACT tests, add that job's process ID at the end: `... run_dp_pipeline.sh 12345 > ...`. Only one job can use the GPU at a time.

### 11. Read the results

```bash
cat eval_result/ACT/my_task/queue.log
cat policy/LeRobotDP/pipeline_my_task.log
grep "Final Result" eval_result/*/my_task/deploy/*/log.log
```

### Things to watch out for

- **The GPU (8 GB) runs one job at a time.** Collection, training and testing must not overlap. Check with `nvidia-smi`.
- **Always set `HEADLESS=1`** for collection and testing. Without it, the simulator tries to open a window and freezes or crashes.
- **Use `nohup setsid ... &`** for anything long, so it survives closing VS Code.
- **If your task uses a different robot or gripper**, the joint counts change. ACT expects 9 values and Diffusion Policy uses the first 8. Update `state_dim` in the ACT config and `STATE_DIM` in `policy/LeRobotDP/convert_to_lerobot.py`.
