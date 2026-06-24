# Workflow Selection Guide

Use this guide first for any `TTRL` edit unless the ownership path is already proven.

## First-Pass Map

1. Read `/shared_disk/users/fanyahao/TTRL/legged_lab/envs/README.md` and the relevant script entrypoint.
2. Confirm the task id in `legged_lab/envs/__init__.py`.
3. Identify whether the request starts in registration, env behavior, task logic, sim or asset, or training.
4. Identify whether the request changes a contract:
   - observation shape or meaning
   - action shape or meaning
   - reset or serve lifecycle
   - task id or config selection
   - checkpoint or resume behavior
5. Load one recipe and one source note before editing.

## Workflow Signals

### Registration Or Config Workflow

Use this path when the request mentions task ids, train/eval variants, CLI task selection, or config changes.

First files:

- `legged_lab/envs/__init__.py`
- `legged_lab/utils/task_registry.py`
- `legged_lab/envs/g1_tt_latent_skill_22dof_right_arm/g1_planner_config.py`
- `legged_lab/scripts/train.py`, `play.py`, or `eval.py`

Then load:

- [task-customization.md](../recipes/task-customization.md) or [task-authoring.md](../recipes/task-authoring.md)
- [task-registration.md](../source/task-registration.md)

### Env Behavior Workflow

Use this path when the request mentions observations, actions, resets, serving, buffers, planner behavior, or prediction visuals.

First files:

- `legged_lab/envs/base/tt_env.py`
- `legged_lab/envs/base/tt_env_config.py`
- `legged_lab/envs/g1_tt_latent_skill_22dof_right_arm/g1_planner_env.py`
- `legged_lab/envs/g1_tt_latent_skill_22dof_right_arm/g1_planner_config.py`

Then load:

- [task-customization.md](../recipes/task-customization.md)
- [env-base.md](../source/env-base.md) or [g1-planner-task.md](../source/g1-planner-task.md)

### Task Logic Workflow

Use this path when the request is about reward terms, event terms, curriculum, serve data logic, or domain randomization.

First files:

- `legged_lab/mdp/rewards.py`
- `legged_lab/mdp/events.py`
- `legged_lab/mdp/curriculums.py`
- `legged_lab/mdp/ball_serve_randomization.py`
- the relevant reward or event cfg in `g1_planner_config.py`

Then load:

- [task-customization.md](../recipes/task-customization.md)
- [mdp.md](../source/mdp.md)

### Sim Or Asset Workflow

Use this path when the request mentions robot joints, action scale contract, ball or table properties, aerodynamics, or scene object behavior.

First files:

- `legged_lab/assets/unitree/g1_tt.py`
- `legged_lab/assets/table_tennis/ball.py`
- `legged_lab/assets/table_tennis/table.py`
- `legged_lab/physics/aerodynamics.py`
- `legged_lab/envs/base/tt_env.py`

Then load:

- [task-customization.md](../recipes/task-customization.md)
- [assets.md](../source/assets.md) or [physics.md](../source/physics.md)

### Training Workflow

Use this path when the request mentions `--predictor`, runner selection, policy modules, latent-skill bundle loading, wrappers, resume, play, eval, or export.

First files:

- `legged_lab/scripts/train.py`
- `legged_lab/scripts/play.py`
- `legged_lab/scripts/eval.py`
- `legged_lab/utils/gym_env_adapter.py`
- `legged_lab/utils/cli_args.py`
- `rsl_rl/rsl_rl/runners/`
- `rsl_rl/rsl_rl/modules/`

Then load:

- [training-extension.md](../recipes/training-extension.md)
- [scripts.md](../source/scripts.md) or [rsl-rl.md](../source/rsl-rl.md)

## Fast Routing Hints

- “改奖励” -> `g1_planner_config.py` reward cfg and `legged_lab/mdp/rewards.py`
- “改观测” -> `TTEnv.get_observations()` or `G1PlannerEnv` observation assembly, then wrapper and policy contract
- “改动作 contract” -> `g1_planner_config.py`, `TTEnv` or `G1PlannerEnv`, `gym_env_adapter.py`, runner policy dim checks
- “改 reset / serve” -> `TTEnv.reset*`, serve buffers, `ball_reset_ids`, `ball_serve_randomization.py`
- “改 predictor / runner / 模型结构” -> `train.py`, `cli_args.py`, `gym_env_adapter.py`, `rsl_rl/runners`, `rsl_rl/modules`
- “改 ball / table / robot / sim 参数” -> `assets/` or `physics/`, then env consumers

## Completion Rule

Before editing or concluding:

- Identify the first owner.
- Identify the bridge layers that must stay compatible.
- State whether the change is safe for the existing `g1_planner` checkpoint path or needs a new variant.
