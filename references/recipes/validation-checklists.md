# Validation Checklists

Use the narrowest checks that prove the touched contract.

## General Checks

- Task id resolves from `legged_lab/envs/__init__.py`.
- First-owner file changed, not a random downstream symptom only.
- If action or observation semantics changed, the bridge layer was inspected.
- If checkpoint sensitivity changed, that is stated explicitly.

## Reward Or Logic Checks

- Reward and event terms still return per-env tensors.
- Referenced `SceneEntityCfg` selectors still target the intended joints, bodies, or sensors.
- Planner-specific debug signals or contact expectations still make sense.

## Observation Or Action Checks

- Env-published policy obs dim matches wrapper-published policy obs dim.
- Critic obs path still matches runner expectations if present.
- `num_actions` is still consistent across env, wrapper, and policy module.
- `skill_prior_obs_dim`, latent dims, and direct-arm dims still line up if touched.

## Reset Or Serve Checks

- `ball_reset_ids` semantics still make sense.
- Serve sampler and serve dataset assumptions still match the edited behavior.
- Eval-only changes stay isolated to eval cfg when intended.

## Training And Checkpoint Checks

- `train.py`, `play.py`, and `eval.py` still choose the intended runner.
- `skill_resume_path`, `resume`, `load_run`, and `checkpoint` still route correctly.
- Export or predictor side effects are still isolated to the intended path.

## Skill-Only Checks

For this skill itself:

- `quick_validate.py <skill-dir>` passes
- route-lint passes with no broken links or orphan markdown files
- route checks succeed for at least:
  - reward-weight edit
  - observation or action contract edit
  - predictor or runner edit
  - asset or physics edit

## Suggested Route Checks

The skill should route these prompts as follows:

- “改奖励权重” -> `g1_planner_config.py` and `mdp/rewards.py`
- “改观测或动作 contract” -> `TTEnv` or `G1PlannerEnv`, planner cfg, wrapper, latent-skill bridge, policy module
- “改 predictor runner” -> `train.py`, `cli_args.py`, wrapper, predictor runner
- “改 ball 或 aero” -> `assets/` or `physics/`, then env consumers
