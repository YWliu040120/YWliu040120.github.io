---
title: "Shadow Duo"
collection: portfolio
permalink: /portfolio/shadow-duo/
---

## Cooperative Light-and-Shadow Multi-agent RL

[Source code on GitHub](https://github.com/YWliu040120/RL_based_Shadow-Duo)

Shadow Duo is a cooperative 2D platform game and multi-agent reinforcement-learning environment. **Light** travels along a safe upper track and adjusts the light angle to build shadow bridges; **Shadow** crosses one-way platforms, collects gems, and activates ordered checkpoints. The two agents must coordinate to unlock each objective before reaching their exits.

The repository now contains fourteen missions organized into three suites:

- **D01-D08 — diverse routes:** hills, vertical climbs, return routes, timed gates, and crossed corridors. D08 builds witnessed random ruins from varied templates, platform positions, and gate timing.
- **D09-D11 — dynamic cooperation:** a continuously moving shadow bridge, a switch that Shadow must operate to release Light's rail, and physical shuttle platforms that require waiting, boarding, riding, and dismounting.
- **D12-D14 — planning under constraints:** finite light energy and cooperative charging, genuine route choices with different costs, and witnessed procedural graphs combining branches, moving platforms, dynamic bridges, and closed routes.

Horizontal and vertical camera scrolling plus a minimap keep both agents visible across the longer routes. Procedural maps use rejection sampling and retain the requested seed, accepted candidate seed, rejection count, and a successful scripted witness.

The project provides:

- A PettingZoo Parallel environment with a shared team reward, `Discrete(9)` actions for Light, and `Discrete(6)` actions for Shadow.
- Three compressed global observation modes: 96 dimensions for D01-D08, 128 for D09-D11, and 192 for D12-D14, selected automatically by the environment.
- A complete imitation-to-RL pipeline: behavior cloning, three DAgger rounds, critic warm-up, curriculum learning, and MAPPO with potential-based rewards.
- Separate actor and critic learning rates, exact-KL actor constraints, validation-triggered actor rollback, resumable training, checkpoint selection, and TensorBoard logging.
- Deterministic evaluation, JSON/CSV experiment export, action replay, MP4 recording, and headless tests for the environment and training stack.

## Published Results

As of December 11, 2026, the repository includes trained checkpoints, logs, deterministic-policy evaluations, action replays, and verified MP4 videos for all three suites. Each reported experiment uses training seed 0 and deterministic test-time actions.

- **Single-level D01:** trained for 3 million environment steps. The PPO-trained `latest.pt` checkpoint completed **100/100** tests in an average of **927 steps** (about 61.8 seconds). The BC + DAgger baseline also completed 100/100 but averaged 962 steps, so PPO improved efficiency by about 3.6% rather than creating the task-completion ability from scratch.
- **D01-D08 curriculum:** trained with an 8-million-step budget. The selected `best.pt` checkpoint, saved at 6,291,456 steps, completed **100/100** tests on every fixed D01-D07 mission and **60/100** generated D08 maps, for an eight-level average of **95%**.
- **D09-D11 curriculum:** after 8 million steps, the final policy completed **100/100** tests on all three fixed missions. Compared with BC, average success rose from **66.7% to 100%**; D11 improved from 0/100 to 100/100. Average completion lengths were 798, 894, and 1,023 steps for D09, D10, and D11.
- **D12-D14 curriculum:** after 12 million steps, the validation-selected `best.pt` checkpoint at 8,945,664 steps achieved **100% on D12**, **100% on D13**, and **53% on 100 generated D14 maps**, for a three-level average of **84.33%**, up from the BC baseline's 34%. The final `latest.pt` was faster on D12 and D13 but slightly weaker on D14, so the reported success model is `best.pt`.

Across the published comparisons, MAPPO adds capabilities that imitation alone does not reliably acquire. It raises the D01-D08 average from **77% to 95%**, solves D11's moving-platform coordination from 0% to 100%, solves D13's energy-constrained branching task from 0% to 100%, and improves procedural D14 from 2% to 53%. It also improves efficiency on several already-solved tasks, although not every level becomes faster.

The scope is deliberately reported conservatively. D01-D07, D09-D13 are fixed layouts, so their repeated deterministic tests are regression checks rather than independent map samples. D08 and D14 each use 100 generated test maps with seeds 20000-20099. D14's best policy still records 24% deaths and 23% timeouts, so procedural generalization remains incomplete. The repository reports one training seed and uses separate 96-, 128-, and 192-dimensional policies for the three suites; it does not claim that one checkpoint covers all fourteen missions.

[View the published models, logs, and videos](https://github.com/YWliu040120/RL_based_Shadow-Duo/tree/main/runs) · [D09-D11 results](https://github.com/YWliu040120/RL_based_Shadow-Duo/tree/main/runs/mechanics_universal/seed_0) · [D12-D14 results](https://github.com/YWliu040120/RL_based_Shadow-Duo/tree/main/runs/planning_universal_v2/seed_0)
