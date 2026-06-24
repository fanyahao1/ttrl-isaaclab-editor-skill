# Physics

Use this note for aerodynamics and ball-dynamics behavior that belongs on the physics side rather than in reward or planner logic.

## Primary Owners

- `legged_lab/physics/aerodynamics.py`
- `legged_lab/physics/aero_model.py`
- env call sites in `legged_lab/envs/base/tt_env.py`

## What This Layer Owns

- aerodynamic force and torque computation
- direct velocity integration fallback for distributed runs
- force application to the ball rigid object

## Key Routing Questions

Ask:

1. Is the request about how forces are computed or parameterized?
2. Or is it about when the env applies those forces or how the resulting state is consumed?

If the first, start in `physics/`.
If the second, start in `TTEnv`.

## Common Requests

### Change Drag Or Magnus Behavior

Start in `AeroForceField` and inspect:

- constructor parameters
- `_compute_forces`
- `apply_to_rigid_object`
- `integrate_velocity`

Then check the env-side call path in `_apply_aero`.

### Change Ball Motion But Not Physics Formula

If the change is really about:

- serve initialization
- reset state
- future-pose prediction
- invalid prediction masking

start in the env, not here.

## Compatibility Note

Physics changes can alter training semantics without changing shapes. Call that out explicitly even when no checkpoint shape breaks.
