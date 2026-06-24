# External IsaacLab Fallback

Use this only when the local `TTRL` tree and this skill do not answer the question.

## Preferred Order

1. Local `TTRL` code
2. Local `legged_lab/envs/README.md`
3. This skill's source notes
4. `isaaclab-rl-skillkit` for general IsaacLab patterns
5. Official IsaacLab docs

## Working Rules

- Do not overwrite local repository truth with generic upstream structure.
- If upstream IsaacLab guidance conflicts with local code, state the conflict and prefer the local implementation unless the user explicitly wants a port or migration.
- Be explicit when borrowing only a pattern from upstream rather than a direct file path.
