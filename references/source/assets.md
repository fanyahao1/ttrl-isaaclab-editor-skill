# Assets

Use this note for robot, ball, and table asset contracts.

## Primary Owners

- `legged_lab/assets/unitree/g1_tt.py`
- `legged_lab/assets/unitree/g1_7dof.py`
- `legged_lab/assets/table_tennis/ball.py`
- `legged_lab/assets/table_tennis/table.py`

## What This Layer Owns

- articulation initial pose
- actuator limits, stiffness, damping, armature
- rigid object spawn properties
- collision and restitution defaults
- USD paths and asset-level contact assumptions

## Common Requests

### Change Ball Or Table Physical Defaults

Start in:

- `table_tennis/ball.py`
- `table_tennis/table.py`

Then inspect env-side consumers if the change affects serving, bounce thresholds, or contact logic.

### Change Robot Joint Or Actuator Contract

Start in `assets/unitree/g1_tt.py`.

Then inspect:

- planner cfg action and observation joint names
- `TTEnv` resolved `action_joint_names` and `obs_joint_names`
- `latent_skill_reference_bridge.py`
- latent-skill actor-critic module if action-scale or direct-action assumptions may change

Treat robot joint-contract changes as checkpoint-sensitive unless proven otherwise.

## Important Boundary

If the request is really “why does the policy output no longer match the robot,” the first owner may be the env or latent-skill bridge, not the asset file. Use asset files for the physical contract, not every downstream symptom.
