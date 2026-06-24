# Edit Layer Decision Tree

Use this after workflow selection. It prevents drifting into `rsl_rl` or shared base classes when the task-local owner is enough.

## Decision Questions

Ask these in order:

1. Is the request changing task registration, env semantics, task logic, sim or asset behavior, or training behavior?
2. Is this an edit to existing `g1_planner` behavior, or should it become a new variant?
3. Would the change alter observation shape, action shape, `skill_prior_obs_dim`, `policy_residual_latent_dim`, direct-arm dims, or `skill_resume_path` behavior?
4. Does the request belong in `G1PlannerEnv` or shared `TTEnv`?
5. Does the request belong in local wrappers or in the runner itself?

## Ownership Table

| Request | First owner | Check next | Avoid first |
| --- | --- | --- | --- |
| Change task id or env cfg selection | `legged_lab/envs/__init__.py` | `task_registry.py`, script entrypoint | `rsl_rl` |
| Change reward weights | `G1PlannerRewardCfg` | `mdp/rewards.py` | runner |
| Add reward term | `mdp/rewards.py` plus `G1PlannerRewardCfg` | validation checklist | policy module |
| Change reset or serve lifecycle | `TTEnv` or `G1PlannerEnv` reset methods | `mdp/events.py`, `ball_serve_randomization.py` | PPO |
| Change planner-specific hit logic | `G1PlannerEnv` | `G1PlannerEnvCfg` | shared base without proof |
| Change general table-tennis observation assembly | `TTEnv.get_observations()` | wrapper and policy dims | algorithm |
| Change latent-skill prior observation contract | `G1PlannerEnv`, `latent_skill_reference_bridge.py`, planner cfg | `rsl_rl` policy module | reward cfg |
| Change action scale or joint contract | asset cfg plus env action mapping | latent-skill bridge and policy checks | play script only |
| Change predictor routing | `train.py`, `play.py`, wrapper, predictor runner | env `update_prediction()` | reward code |
| Change checkpoint loading semantics | `cli_args.py`, train or play or eval script, runner or policy module | compatibility notes | env reward logic |

## Rules Of Thumb

- If only `g1_planner` changes, prefer `G1PlannerEnv` or `G1PlannerEnvCfg`.
- If all table-tennis tasks would need the change, consider `TTEnv` or `TTEnvCfg`.
- If the request changes what the runner sees, inspect `LeggedLabRslRlVecEnvWrapper` before editing `rsl_rl`.
- If action or observation shape changes, treat it as checkpoint-sensitive by default.
- If the README conflicts with code, trust the code and local `legged_lab/envs/README.md`.
