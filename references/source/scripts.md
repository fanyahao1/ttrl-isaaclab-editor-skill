# Scripts And Bridge Layer

Use this note for CLI flags, script entrypoints, wrappers, and the train/play/eval bridge into `rsl_rl`.

## Primary Owners

- `legged_lab/scripts/train.py`
- `legged_lab/scripts/play.py`
- `legged_lab/scripts/eval.py`
- `legged_lab/utils/cli_args.py`
- `legged_lab/utils/gym_env_adapter.py`
- `legged_lab/utils/latent_skill_reference_bridge.py`

## What This Layer Owns

- CLI task and checkpoint argument handling
- runner selection, including `--predictor`
- task resolution through `task_registry`
- wrapping local env outputs into gym and `VecEnv` contracts
- latent-skill reference action-scale and default-pose bridging

## Current Facts

- `train.py` chooses `OnPolicyPredictorRegressionRunner` only when `--predictor` is set.
- `play.py` can also choose the predictor runner for inference.
- `eval.py` currently uses `OnPolicyRunner`.
- `cli_args.py` propagates `skill_resume_path`, `resume`, `load_run`, and `checkpoint`.
- `LeggedLabGymEnvAdapter` publishes batched gym spaces from the local env contract.
- `LeggedLabRslRlVecEnvWrapper` publishes `policy` observations and folds `terminated` or `truncated` into `dones`.

## Common Requests

### Change CLI Behavior

Start in `cli_args.py`, then inspect the corresponding script.

### Change Wrapper Semantics

Start in `gym_env_adapter.py`.

Common cases:

- wrong action dim exposed to the runner
- wrong observation group exposed to the runner
- wrong timeout semantics or extras mapping

### Change Latent-Skill Reference Bridge

Start in `latent_skill_reference_bridge.py` when the request is about:

- reference action scale
- default joint pose resolution
- joint-order validation
- prior observation construction

Then inspect planner env and policy module consumers.

## Avoid First

- Do not start in scripts for a reward formula change.
- Do not start in wrappers for a task-id registration issue.
