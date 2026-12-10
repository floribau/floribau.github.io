---
title: GRPO
date: 2025-07-18
links:
  - type: code
    url: https://github.com/floribau/stable-baselines3-contrib-grpo/tree/contrib-grpo
  - type: site
    url: https://stable-baselines3.readthedocs.io/
tags:
  - Reinforcement Learning
  - PyTorch
---

I implemented an open source version of DeepSeek's GRPO algorithm ([Shao et al., 2024](https://arxiv.org/abs/2402.03300)) based on stable-baselines3. The project goal was to investigate whether the algorithm could be extended to work in classic RL tasks. I trained the algorithm on various gym environments and evaluated it against PPO and RLOO. The implementation was done with PyTorch.

<!--more-->

### References

- Shao, Z., et al. (2024). *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models*. [arXiv:2402.03300](https://arxiv.org/abs/2402.03300)
