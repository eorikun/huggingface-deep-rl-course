# Hugging Face Deep RL Course - completed notebooks

Completed notebooks for the free [Hugging Face Deep Reinforcement Learning Course](https://huggingface.co/learn/deep-rl-course).
Every exercise is filled in, so you can run each hands-on top to bottom and follow how the agent is built,
trained, evaluated and pushed to the Hugging Face Hub.

The official notebooks no longer run as-is on today's Colab (Python 3.12): several pinned packages don't install any more, and newer
`gymnasium` releases removed `LunarLander-v2` and `Taxi-v3`. These versions pin working package versions and port the code where needed.

> **Learn first, then compare.** You'll get much more out of the course if you try each exercise yourself in the
> [official notebooks](https://github.com/huggingface/deep-rl-class/tree/main/notebooks) and use these when you're stuck or want to check your work.

## Notebooks

| Unit | Topic | Algorithm | Notebook |
|---|---|---|---|
| 1 | Lunar Lander | PPO (Stable-Baselines3) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/eorikun/huggingface-deep-rl-course/blob/main/notebooks/unit1.ipynb) |
| 2 | FrozenLake and Taxi | Q-Learning from scratch | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/eorikun/huggingface-deep-rl-course/blob/main/notebooks/unit2.ipynb) |
| 3 | Space Invaders from pixels | DQN (RL Baselines3 Zoo) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/eorikun/huggingface-deep-rl-course/blob/main/notebooks/unit3.ipynb) |
| 4 | CartPole and Pixelcopter | REINFORCE (PyTorch) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/eorikun/huggingface-deep-rl-course/blob/main/notebooks/unit4.ipynb) |
| 5 | SnowballTarget and Pyramids | PPO + curiosity (Unity ML-Agents) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/eorikun/huggingface-deep-rl-course/blob/main/notebooks/unit5.ipynb) |
| 6 | Panda robot arm | A2C (Stable-Baselines3) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/eorikun/huggingface-deep-rl-course/blob/main/notebooks/unit6.ipynb) |
| 7 | SoccerTwos 2v2 (AI vs AI) | MA-POCA + self-play (ML-Agents) | [unit7.ipynb](notebooks/unit7.ipynb) - run locally (5-8 h of training) |
| 8.1 | Lunar Lander | PPO from scratch (CleanRL style) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/eorikun/huggingface-deep-rl-course/blob/main/notebooks/unit8_part1.ipynb) |
| 8.2 | Doom: Health Gathering Supreme | APPO (Sample Factory) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/eorikun/huggingface-deep-rl-course/blob/main/notebooks/unit8_part2.ipynb) |

Each notebook's first cell lists exactly what was changed compared with the course version.

## How to use

1. Click **Open in Colab** and switch the runtime to a GPU (`Runtime > Change runtime type`).
2. Run the cells in order. Where a notebook restarts the runtime after installing packages, continue from the next cell.
3. Replace `YOUR_HF_USERNAME` with your Hugging Face username before the push cells, and log in with a token that has **write** access.

## Certification

To get the course certificate, your pushed models must reach each unit's minimum result, where **result = mean reward - std of reward**:

| Unit | Environment | Minimum result |
|---|---|---|
| 1 | LunarLander | 200 |
| 2 | Taxi-v3 | 4 |
| 3 | SpaceInvadersNoFrameskip-v4 | 200 |
| 4 | CartPole-v1 / Pixelcopter-PLE-v0 | 350 / 5 |
| 5 | SnowballTarget, Pyramids | push a model |
| 6 | PandaReachDense-v3 | -3.5 |
| 7 | SoccerTwos | push a model |
| 8.1 | LunarLander (custom PPO) | push a model |
| 8.2 | doom_health_gathering_supreme | 5 |

Check your progress with the [certification app](https://huggingface.co/spaces/huggingface-projects/Deep-RL-Course-Certification).
It finds models by their tags, which is why Units 1 and 8.1 also add the old `LunarLander-v2` tag after pushing.

Tips that made the difference for me:
- **Evaluate greedily** (always take the best action) before pushing. It lowers the standard deviation, which counts against you.
- For simple environments with small networks (CartPole, Panda, LunarLander PPO), the **CPU is often faster than the GPU**, because the
  physics simulation is the bottleneck. Running several environments in parallel helps more than a GPU.

## Credits and license

All course content, notebooks and explanations are by the [Hugging Face Deep RL Course](https://github.com/huggingface/deep-rl-class) team
(Thomas Simonini and contributors), licensed under the [Apache License 2.0](LICENSE). This repository modifies those notebooks
as described in [NOTICE](NOTICE) and each notebook's first cell, and is released under the same license.
It is not affiliated with or endorsed by Hugging Face.
