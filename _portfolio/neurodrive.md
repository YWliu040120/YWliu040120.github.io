---
title: "NeuroDrive"
collection: portfolio
permalink: /portfolio/neurodrive/
---

## PPO-based Procedural Racing Environment

[Source code on GitHub](https://github.com/YWliu040120/PPO-based-neurodrive)

NeuroDrive is a compact study in reinforcement-learning environment design. A PPO agent controls steering and throttle using only normalized LiDAR beams, speed, and heading error, without direct access to the track map.

Key engineering elements include:

- Four procedurally generated closed-track styles with variable road width and geometry validation.
- Vectorized NumPy LiDAR ray casting and kinematic bicycle-model vehicle dynamics.
- Optional obstacles, up to three scripted rivals, boost pads, slow zones, and one-hit shields.
- Exploit-resistant reward shaping: forward progress, a one-time monotonic lap bonus, time cost, and crash penalty.
- Gymnasium compatibility, Stable-Baselines3 PPO training, behavior tests, CI, and one-command MP4/GIF recording.

In the repository's reported mixed-track evaluation on 20 fixed random tracks, the final policy completed three laps and won 14 races. A regression test guards against a discovered reward hack in which an early policy oscillated across the start line to repeatedly collect lap bonuses.

This repository acknowledges and builds on the open-source NeuroDrive project by Yahia Ferchichi.
