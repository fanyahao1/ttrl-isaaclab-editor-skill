# Task Registration

Use this note for task ids, task-to-cfg mapping, and script-side task resolution.

## Primary Owners

- `legged_lab/envs/__init__.py`
- `legged_lab/utils/task_registry.py`
- `legged_lab/envs/g1_tt_latent_skill_22dof_right_arm/__init__.py`
- `legged_lab/scripts/train.py`
- `legged_lab/scripts/play.py`
- `legged_lab/scripts/eval.py`

## Current Facts

- The active registered task ids are `g1_planner` and `g1_planner_eval`.
- Both register through `task_registry.register(...)`.
- Both currently use `G1PlannerEnv`.
- `g1_planner` uses `G1PlannerEnvCfg()` and `G1PlannerAgentCfg()`.
- `g1_planner_eval` uses `G1PlannerEvalEnvCfg()` and `G1PlannerAgentCfg()`.
- `train.py`, `play.py`, and `eval.py` all resolve the task through `task_registry.get_cfgs(...)` and `get_task_class(...)`.

## What This Layer Owns

- task id names
- which env class a task id maps to
- which env cfg and agent cfg instances are used
- which task ids are available to CLI entrypoints

## Common Requests

### Add A New Variant

If a change needs a new task id:

1. Add the cfg or env class first.
2. Register the new id in `legged_lab/envs/__init__.py`.
3. Keep the old ids intact unless the user explicitly wants migration.

### Clarify Train Versus Eval

If behavior should diverge only for eval:

- prefer a distinct eval cfg and eval task id
- avoid mutating `g1_planner` defaults if train behavior should remain stable

## Do Not Start Here

- Do not edit runners first for a task-id problem.
- Do not trust `TTRL/README.md` task ids over `legged_lab/envs/__init__.py`; the README still mentions older `t1_tt` examples.
