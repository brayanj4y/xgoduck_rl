# xgoduck rl

train xgoduck, a small two-legged robot, in these reinforcement-learning environments. its shape and inertia differ from microduck's. policies are trained with ppo on [mjlab](https://github.com/mujocolab/mjlab) (mujoco warp) and exported to onnx.

## acknowledgments

this repository is a downstream project based on [microduck_rl](https://github.com/pollen-robotics/microduck_rl) by [pollen robotics](https://github.com/pollen-robotics). training runs on [mjlab](https://github.com/mujocolab/mjlab). joint actuation uses [bam](https://github.com/Rhoban/bam) (better actuator models) from rhoban.

thank you to the authors of those projects.

## what is different

the task code follows the microduck recipes, but the robot does not:

- the mjcf and meshes use the xgoduck model (`src/mjlab_microduck/robot/xgoduck/`).
- actuators are the hls1910 bam model in `src/mjlab_microduck/robot/xgoduck/params/1910_m6.json`, not the microduck xl330.

## install

you need a cuda gpu, python 3.12, and [uv](https://docs.astral.sh/uv/).

```bash
cd xgoduck_rl
uv sync
```

on arm machines (dgx spark / gb10, jetson), the first `uv sync` downloads a large cuda wheel and uv's default 30 s http timeout can abort it. set `UV_HTTP_TIMEOUT=600` for that first sync.

## train

from the repository root:

```bash
uv run train Mjlab-Velocity-Flat-XgoDuck --env.scene.num-envs 4096
uv run train Mjlab-Velocity-Swizzle-XgoDuck --env.scene.num-envs 4096
```

`uv run list-envs` prints every registered task. xgoduck checkpoints and tensorboard logs go under `logs/rsl_rl/<experiment>/`.

| task | terrain | experiment directory |
|---|---|---|
| `Mjlab-Velocity-Flat-XgoDuck` | flat | `logs/rsl_rl/xgoduck_velocity/` |
| `Mjlab-Velocity-Rough-XgoDuck` | rough | `logs/rsl_rl/xgoduck_velocity/` |
| `Mjlab-StandUp-Flat-XgoDuck` | flat | `logs/rsl_rl/xgoduck_standup/` |
| `Mjlab-StandUp-Rough-XgoDuck` | rough | `logs/rsl_rl/xgoduck_standup/` |
| `Mjlab-GroundPick-Flat-XgoDuck` | flat | `logs/rsl_rl/xgoduck_ground_pick/` |
| `Mjlab-GroundPick-Rough-XgoDuck` | rough | `logs/rsl_rl/xgoduck_ground_pick/` |
| `Mjlab-SitStand-Flat-XgoDuck` | flat | `logs/rsl_rl/xgoduck_sitstand/` |
| `Mjlab-SitStand-Rough-XgoDuck` | rough | `logs/rsl_rl/xgoduck_sitstand/` |
| `Mjlab-BallKick-Flat-XgoDuck` | flat | `logs/rsl_rl/xgoduck_ball_kick_right/` |
| `Mjlab-BallKick-Left-Flat-XgoDuck` | flat | `logs/rsl_rl/xgoduck_ball_kick_left/` |
| `Mjlab-Roulade-Flat-XgoDuck` | flat | `logs/rsl_rl/xgoduck_roulade/` |
| `Mjlab-Roulade-Angle-Flat-XgoDuck` | flat | `logs/rsl_rl/xgoduck_roulade_angle/` |
| `Mjlab-Velocity-Swizzle-XgoDuck` | flat | `logs/rsl_rl/xgoduck_velocity_swizzle/` |

both roulade tasks start standing and run for seven seconds, including standing
after the roll. the baseline retains the original observations and deployment
interface. the angle variant replaces one of the last six zero-padding values
with signed cumulative rotation in radians; the other five stay zero. training
adds uniform ±30° angle noise. it uses the same rewards as the baseline, with
no extra 360° angle-tracking reward. its runtime must accumulate the sagittal
angle from imu orientation (see `mdp._roulade_pitch_angle`), starting at zero
on skill entry. both actors have 61 inputs.

## play

`play` with no checkpoint flag loads the newest `model_*.pt` in that task's experiment directory:

```bash
uv run play Mjlab-Velocity-Flat-XgoDuck
uv run play Mjlab-Velocity-Swizzle-XgoDuck
```

pass `--checkpoint-file path/to/model_XXXX.pt` to choose a specific checkpoint.

## onnx

export bakes observation normalization into the graph. run it from the repository root and point it at a trained checkpoint:

```bash
uv run python scripts/export.py Mjlab-Velocity-Flat-XgoDuck \
    --checkpoint-file logs/rsl_rl/xgoduck_velocity/<run>/model_XXXX.pt \
    --onnx-file logs/rsl_rl/xgoduck_velocity/<run>/<run>.onnx
```

if you omit `--onnx-file`, the file is written to `output.onnx` in the current directory. `*.onnx` is gitignored. keep the export next to the run that produced it, for example `logs/rsl_rl/xgoduck_velocity/<run>/<run>.onnx`.

## license

the code is licensed under apache 2.0. see [license](LICENSE).
