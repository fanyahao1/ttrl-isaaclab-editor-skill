# MDP Layer

Use this note for reward, event, curriculum, and serve-randomization code.

## Primary Owners

- `legged_lab/mdp/rewards.py`
- `legged_lab/mdp/events.py`
- `legged_lab/mdp/curriculums.py`
- `legged_lab/mdp/ball_serve_randomization.py`
- `legged_lab/mdp/__init__.py`

## What This Layer Owns

- reward computations used by reward cfgs
- event and randomization functions referenced from env cfgs
- curriculum helpers
- serve randomization helpers that do not belong directly inside the env class

## Common Request Routing

### Change Reward Weight

Start in the cfg, not here:

- `G1PlannerRewardCfg` in `g1_planner_config.py`

Only come here if the formula itself changes.

### Add Or Change Reward Formula

1. Edit `legged_lab/mdp/rewards.py`.
2. Wire the function into `G1PlannerRewardCfg`.
3. Validate expected shapes and sensor selectors.

### Change Reset Or Domain Randomization Helper

1. Start in `G1PlannerEventCfg` or `TTEnvCfg` domain-rand config.
2. Then edit the corresponding function in `events.py`.

### Change Serve Sampling Logic

Inspect:

- `TTEnv` serve lifecycle
- `ball_serve_randomization.py`

Decide carefully whether the owner is env state management or pure helper logic.

## Avoid First

- Do not start in `mdp` for a task-id problem.
- Do not start in `mdp` for a wrapper or runner issue.
- Do not start in `mdp` when only a cfg constant needs adjustment.
