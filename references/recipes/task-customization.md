# Task Customization

Use this for edits to existing `g1_planner` or `g1_planner_eval` behavior.

## Reward Changes

For “改 reward 权重”:

1. Start in `legged_lab/envs/g1_tt_latent_skill_22dof_right_arm/g1_planner_config.py`.
2. Find the relevant term inside `G1PlannerRewardCfg`.
3. If only the weight changes, stop there unless parameters also change.

For “新增 reward term” or “改 reward 计算”:

1. Add or change the function in `legged_lab/mdp/rewards.py`.
2. Wire it into `G1PlannerRewardCfg`.
3. Check whether any planner debug stats or contact signals are assumed elsewhere.

Always check:

- reward shape remains `(num_envs,)`
- any `SceneEntityCfg` selectors still resolve the intended bodies or joints
- existing checkpoint compatibility is semantic-only, not shape-breaking

## Observation Changes

For “改观测”:

1. Decide whether the owner is `TTEnv.get_observations()` or planner-specific `G1PlannerEnv`.
2. Inspect `legged_lab/utils/gym_env_adapter.py` because the wrapper re-exposes `policy` and `critic` groups.
3. If latent-skill prior observations are touched, inspect:
   - `legged_lab/utils/latent_skill_reference_bridge.py`
   - planner cfg fields such as `skill_prior_obs_dim`
   - `rsl_rl/rsl_rl/modules/latent_skill_actor_critic.py`

Always check:

- policy obs dim stays consistent
- critic obs dim stays consistent if present
- `skill_prior_obs_dim` still matches the actual slice
- play, eval, and resume still load the same checkpoint path if no shape change was intended

## Action Changes

For “改动作” or “改 action contract”:

1. Start with `G1PlannerEnvCfg` and `TTEnvCfg` action-related fields.
2. Inspect `TTEnv` or `G1PlannerEnv` action mapping and clipping.
3. Inspect `latent_skill_reference_bridge.py` and `latent_skill_actor_critic.py` if the change touches latent-skill or direct-arm behavior.
4. Inspect `LeggedLabGymEnvAdapter` and `LeggedLabRslRlVecEnvWrapper` because they publish `num_actions` to the runner.

Treat this as checkpoint-sensitive unless proven otherwise.

## Reset, Serve, And Eval Behavior

For reset or serve edits:

1. Start in `TTEnv.reset`, `reset_ball`, `_task_reset`, `_task_reset_ball`, serve sampler setup, and `ball_reset_ids`.
2. Load `mdp.md` if events or serve randomization helpers are involved.
3. For eval-only behavior, inspect `G1PlannerEvalEnvCfg` first before changing training defaults.

For domain randomization:

1. Start in `G1PlannerDomainRandCfg` and `G1PlannerEventCfg`.
2. Then inspect `mdp/events.py`.

## Minimal Search Paths

Use these searches when routing is unclear:

```bash
rg -n "class G1PlannerRewardCfg|class G1PlannerEnvCfg|class G1PlannerEvalEnvCfg" legged_lab/envs/g1_tt_latent_skill_22dof_right_arm/g1_planner_config.py
rg -n "def get_observations|ball_reset_ids|update_prediction|action_joint_names|obs_joint_names" legged_lab/envs/base/tt_env.py legged_lab/envs/g1_tt_latent_skill_22dof_right_arm/g1_planner_env.py
rg -n "skill_prior_obs_dim|policy_residual_latent_dim|policy_controlled_action_dim|skill_resume_path" legged_lab/envs/g1_tt_latent_skill_22dof_right_arm/g1_planner_config.py
```

## Do Not Start Here

- Do not start in `rsl_rl` for a pure reward tweak.
- Do not start in the top-level `TTRL/README.md` for task ids.
- Do not mutate shared `TTEnv` if the request is planner-only and `G1PlannerEnv` already owns the behavior.
