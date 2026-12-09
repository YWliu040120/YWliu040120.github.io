---
title: "Shadow Duo"
collection: portfolio
permalink: /portfolio/shadow-duo/
---

## Cooperative Light-and-Shadow Multi-agent RL

[Source code on GitHub](https://github.com/YWliu040120/RL_based_Shadow-Duo)

Shadow Duo is a cooperative 2D platform game and multi-agent reinforcement-learning environment. **Light** moves and changes a light source's angle to cast dynamic shadow platforms; **Shadow** uses those platforms to cross gaps, collect required gems, operate mechanisms, and reach the exit. Both agents act simultaneously and share a team objective.

The project provides:

- A PettingZoo Parallel environment with structured 48-dimensional observations, discrete actions for both agents, and global or local observation modes.
- Fixed levels L01-L07 plus a seed-generated L08 level with a scripted solvability witness.
- MAPPO training with dense, sparse, or potential-based rewards.
- Behavior-cloning warm starts, DAgger correction, curriculum learning, multi-seed evaluation, checkpointing, TensorBoard logs, replay, and MP4 recording.
- Headless training and tests covering the environment, lighting mechanics, game rules, training logic, and curriculum pipeline.

## Published Results

As of December 9, 2026, the repository includes trained checkpoints, logs, deterministic-policy evaluations, action replays, and MP4 videos for two long-route experiments:

- **Single-level L01 MAPPO v5:** trained for 3 million environment steps. The best checkpoint completed all 100 evaluation episodes, averaging 986 steps (about 65.7 seconds), with no deaths or timeouts.
- **Eight-level curriculum MAPPO v4:** trained for 5 million environment steps. The best checkpoint completed one deterministic evaluation on each fixed level L01-L07 and completed **20/20** seeded L08 test maps.

The curriculum experiment also isolates the contribution of MAPPO after imitation-learning warm-up. The BC + DAgger checkpoint failed L01-L04 and L06-L07 in the reported full-route checks and scored 0/20 on the same L08 maps; the curriculum MAPPO best checkpoint completed those fixed-level checks and scored 20/20 on L08, averaging 1057.2 steps on successful L08 episodes. On L05, MAPPO reduced the route length from 984 to 889 steps.

These results use training seed 0. L01-L07 are fixed maps, so repeated deterministic runs are not independent map samples; L08 uses test seeds 20000-20019. The repository does not yet report multiple training seeds or claim generalization to arbitrary terrain or unseen mechanisms. It also documents that the final `latest.pt` checkpoint regressed relative to `best.pt`, so demonstrations and evaluation use the validation-selected best checkpoint.

[View the published models, logs, and videos](https://github.com/YWliu040120/RL_based_Shadow-Duo/tree/main/runs)
