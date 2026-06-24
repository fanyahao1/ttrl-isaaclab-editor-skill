# Task Authoring

Use this when the change should become a new task variant, eval variant, or config variant instead of mutating `g1_planner` in place.

## When To Add A Variant

Prefer a new variant when:

- observation shape changes
- action shape or ordering changes
- latent-skill contract changes
- default serving distribution changes in a way that invalidates old checkpoints or evaluations
- eval behavior should diverge materially from train behavior
- you need to preserve old runs while introducing a new experiment path

## Variant Creation Path

1. Start from `legged_lab/envs/g1_tt_latent_skill_22dof_right_arm/g1_planner_config.py`.
2. Add a new cfg subclass or agent cfg subclass if needed.
3. If env logic differs, add a new env subclass only if a cfg-only change is insufficient.
4. Register the new task id in `legged_lab/envs/__init__.py`.
5. Ensure `task_registry.register(...)` points to the intended env class, env cfg instance, and agent cfg instance.
6. Confirm `train.py`, `play.py`, and `eval.py` resolve the new task through `task_registry`.

## Checkpoint Safety Rules

- New observation or action contracts should usually get a new task id.
- New experiment naming should usually get a new `experiment_name`.
- If a new eval variant only changes deterministic settings, a new eval task id may be enough.
- If the old checkpoint should still load, prove compatibility through dims and contract checks before reusing the old task id.

## Typical Variant Shapes

### New Eval Variant

Use a new `*EvalEnvCfg` subclass when the change is limited to:

- noise off
- debug visuals on
- serve sampling strategy
- eval-only speed or range adjustments
- compile flags like `right_arm_ik_use_compile`

### New Training Variant

Use a new task id when the change affects:

- reward composition
- action contract
- observation contract
- planner behavior
- latent-skill bridge assumptions

## Validation Focus

After registration:

- task id resolves from `legged_lab/envs/__init__.py`
- script `--task` path hits the expected cfg
- log root and checkpoint lookup are still understandable
- old and new task ids are not silently pointing to the same incompatible behavior
