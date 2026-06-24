# RSL-RL Layer

Use this note for training-side runners, latent-skill policy modules, algorithm wiring, and serialization-sensitive behavior.

## Primary Owners

- `rsl_rl/rsl_rl/runners/on_policy_runner.py`
- `rsl_rl/rsl_rl/runners/on_policy_predictor_regression_runner.py`
- `rsl_rl/rsl_rl/modules/latent_skill_actor_critic.py`
- related modules under `rsl_rl/rsl_rl/modules/`

## What This Layer Owns

- runner behavior after the wrapper contract is established
- PPO or distillation training loop behavior
- predictor training loop behavior
- policy module dimensions and latent-skill loading behavior
- serialization expectations for checkpoints and exported policies

## Common Request Routing

### Change Runner Selection Or Predictor Path

Start in scripts and wrapper first.

Only edit runners after confirming the task-to-runner path is correct.

### Change Latent-Skill Policy Contract

Inspect:

- `LabLatentSkillActorCritic` or planner-specific subclasses
- `skill_resume_path`
- expected joint names
- prior observation slice assumptions
- `allow_uninitialized_skill_bundle`

Then confirm the env still publishes the same contract.

### Change Logging, Save, Resume, Or Export

Inspect:

- runner save or load code
- script path resolution
- whether predictor and policy export behavior remain consistent

## Avoid First

- Do not start here for reward, serve, or planner hit-logic changes.
- Do not start here if the wrapper already exposes the wrong shape.
