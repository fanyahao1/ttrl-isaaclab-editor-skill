# G1 Planner Task

Use this note for planner-specific behavior, cfg, latent-skill integration, and eval specialization.

## Primary Owners

- `legged_lab/envs/g1_tt_latent_skill_22dof_right_arm/g1_planner_env.py`
- `legged_lab/envs/g1_tt_latent_skill_22dof_right_arm/g1_planner_config.py`

## What This Task Layer Owns

- planner-specific scene additions and visuals
- planner-specific hit projection and right-arm replanning logic
- planner-specific observation additions
- planner-specific latent-skill action contract assumptions
- planner reward and domain-rand defaults
- train versus eval cfg differences

## Current Contract Facts

- Main task ids are `g1_planner` and `g1_planner_eval`.
- `G1PlannerEnvCfg` sets:
  - `policy_residual_latent_dim = 32`
  - `policy_controlled_action_dim = 7`
  - `skill_prior_obs_dim = 93`
- `G1PlannerEvalEnvCfg` disables noise, enables debug visuals, adjusts serve sampling, and turns off compiled right-arm IK.
- `G1PlannerAgentCfg` uses a latent-skill planner policy and algorithm config.

## Key Symbols

Start here for planner routing:

- `G1PlannerEnv`
- `_init_task_buffers`
- planner replanning and hit-projection logic
- `_assert_latent_skill_joint_order`
- `set_action_decoder`
- `G1PlannerRewardCfg`
- `G1PlannerDomainRandCfg`
- `LatentSkill22DofRightArmPlannerPolicyCfg`
- `G1PlannerEnvCfg`
- `G1PlannerEvalEnvCfg`

## Common Requests

### Planner Behavior Change

For changes to hit timing, forehand or backhand routing, right-arm recovery, or hit projection:

- start in `G1PlannerEnv`
- only fall back to `TTEnv` if the owner is clearly shared

### Planner Reward Or Domain Rand

Start in `G1PlannerRewardCfg` or `G1PlannerDomainRandCfg`, then jump to `mdp.py` helpers as needed.

### Latent-Skill Contract Change

If the request touches:

- direct-arm dims
- latent dims
- prior observation shape
- joint ordering
- skill bundle loading

inspect in one pass:

- planner cfg
- `G1PlannerEnv`
- `latent_skill_reference_bridge.py`
- `latent_skill_actor_critic.py`

Treat this as checkpoint-sensitive.

## Do Not Start Here

- Do not start in `rsl_rl` for a pure planner hit-logic change.
- Do not mutate planner cfg constants in `legged_lab/envs/README.md`; change the code owner instead.
