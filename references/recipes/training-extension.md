# Training Extension

Use this for runner, predictor, policy, latent-skill, wrapper, resume, export, or checkpoint-path changes.

## First Owners

Start with the narrowest local owner:

- CLI flag semantics -> `legged_lab/utils/cli_args.py`
- task to runner selection -> `legged_lab/scripts/train.py` or `play.py`
- wrapper bridge or observation publishing -> `legged_lab/utils/gym_env_adapter.py`
- predictor loop -> `rsl_rl/rsl_rl/runners/on_policy_predictor_regression_runner.py`
- general PPO runner behavior -> `rsl_rl/rsl_rl/runners/on_policy_runner.py`
- latent-skill actor-critic contract -> `rsl_rl/rsl_rl/modules/latent_skill_actor_critic.py`
- reference joint-action context helpers -> `legged_lab/utils/latent_skill_reference_bridge.py`

## Predictor Changes

For `--predictor` work:

1. Start in `legged_lab/scripts/train.py` and `play.py`.
2. Confirm where `OnPolicyPredictorRegressionRunner` is selected.
3. Inspect env-side `update_prediction()` and future-pose fields in `TTEnv`.
4. Only then edit predictor runner internals.

Always check:

- predictor path does not break the non-predictor runner
- play and train are still consistent about when predictor weights load
- exported predictor assets still go to the intended directory

## Latent-Skill Or Policy Contract Changes

For policy or skill-bundle work:

1. Start in planner config policy classes.
2. Inspect `LabLatentSkill22DofRightArmActorCritic` and supporting helpers.
3. Inspect `latent_skill_reference_bridge.py` for joint ordering, action scale, and default pose context.
4. Verify the env still publishes the expected prior observation slice and action dim.

Treat these as checkpoint-sensitive by default.

## Resume And Checkpoint Changes

For `resume`, `checkpoint`, or `skill_resume_path` work:

1. Start in `cli_args.py`.
2. Inspect `train.py`, `play.py`, and `eval.py` path resolution.
3. Then inspect runner or policy loading behavior.

Always check:

- fresh training behavior
- resume behavior
- play or eval loading behavior
- whether `skill_resume_path` is required only for fresh training as local docs state

## Wrapper And Bridge Changes

If the runner sees the wrong obs or action contract:

1. Inspect `LeggedLabGymEnvAdapter._configure_gym_spaces`.
2. Inspect `LeggedLabRslRlVecEnvWrapper.step`, `reset`, and `get_observations`.
3. Inspect env-side extras and `time_outs`.
4. Only then touch `rsl_rl`.

## Do Not Start Here

- Do not change `rsl_rl` first for a pure CLI routing issue.
- Do not change the predictor runner first if the env contract is wrong.
- Do not change latent-skill modules first if planner cfg dims are already inconsistent.
