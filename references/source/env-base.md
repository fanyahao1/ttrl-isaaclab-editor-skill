# Env Base

Use this note when the request belongs to shared table-tennis env behavior instead of planner-only logic.

## Primary Owners

- `legged_lab/envs/base/tt_env.py`
- `legged_lab/envs/base/tt_env_config.py`

## What TTEnv Owns

`TTEnv` is the shared table-tennis env base. It owns:

- scene construction through `TTSceneCfg`
- robot, ball, table, and contact-sensor setup
- shared buffers and env lifecycle
- ball serve sampling and serve dataset integration
- shared future-ball prediction state
- shared observation assembly
- `time_outs` and reset bookkeeping
- the env-side `update_prediction()` bridge used by predictor paths

## High-Value Symbols

Start with these symbols when routing:

- `TTEnv.__init__`
- `_build_scene_cfg`
- `init_buffers`
- `_task_reset`
- `_task_reset_ball`
- `_init_ball_serve_sampler`
- `get_observations`
- `update_prediction`
- `ball_reset_ids`
- `action_joint_names`
- `obs_joint_names`

## Common Request Routing

### Shared Observation Or Buffer Change

Start in `TTEnv.get_observations()` when the change affects all table-tennis tasks, not just planner-specific logic.

Then inspect:

- `TTEnvCfg` normalization and noise fields
- `LeggedLabGymEnvAdapter`
- `LeggedLabRslRlVecEnvWrapper`

### Shared Reset Or Serve Change

Start in:

- serve sampler setup
- shared reset helpers
- ball reset conditions and `ball_reset_ids`

Then inspect:

- `mdp/events.py`
- `mdp/ball_serve_randomization.py`

### Shared Prediction Bridge Change

Start in:

- future-ball pose buffers
- `update_prediction()`
- visualization helpers

Then inspect:

- predictor runner
- planner task consumers if they read planner-specific future-pose fields

## Do Not Start Here

- Do not edit `TTEnv` first for planner-only hit-plane logic or right-arm replanning.
- Do not edit shared base if the owner is clearly `G1PlannerEnv`.
