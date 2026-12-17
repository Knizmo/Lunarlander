# EventHorizon

> The point of no return: once you start learning machine learning, there's no going back.

Teaching an AI agent to land a spaceship on the moon using **reinforcement learning** — and learning machine learning along the way.

This is step 1 of a bigger journey:

**CartPole → LunarLander → Atari → my own game → The Binding of Isaac**

## Goal

Train an agent that **solves** `LunarLander-v3` from [Gymnasium](https://gymnasium.farama.org/):
an average score of **200 or more over 100 episodes**.

## Rules I follow

- I write every line of code myself.
- I understand *why* something works before moving on.
- Every experiment gets written down (what I changed, what happened, what I learned).

## Roadmap

The work is split into milestones. Each one is a set of GitHub issues — open them in order.

| # | Milestone | What I'll be able to do |
|---|---|---|
| 0 | Foundations | Explain the core ideas of reinforcement learning |
| 1 | Setup & first contact | Run LunarLander and understand what the agent sees |
| 2 | First trained agent (PPO) | Train, evaluate, save and watch an agent that lands |
| 3 | Experiments | Compare algorithms and settings like a scientist |
| 4 | Going deeper | Build an algorithm myself, without a library |

## Algorithms

- **PPO** — main algorithm (stable, beginner-friendly)
- **DQN** — to compare against PPO
- **A2C** — simpler, faster, less stable
- **SAC / TD3** — for the continuous version of LunarLander
- **Q-learning (table)** and **REINFORCE** — the basics, to understand how it all works inside

## Resources

- [Hugging Face Deep RL Course](https://huggingface.co/learn/deep-rl-course) — Unit 1 is LunarLander
- [Gymnasium — LunarLander](https://gymnasium.farama.org/environments/box2d/lunar_lander/)
- [Stable-Baselines3 docs](https://stable-baselines3.readthedocs.io/) — read *RL Tips and Tricks*
- [RL Baselines3 Zoo](https://github.com/DLR-RM/rl-baselines3-zoo) — tuned settings
- [OpenAI Spinning Up](https://spinningup.openai.com/) — how the algorithms work
- [Sutton & Barto — Reinforcement Learning: An Introduction](http://incompleteideas.net/book/the-book-2nd.html) — free book

## Learning log

| Date | What I did | Best mean reward | What I learned |
|---|---|---|---|
| | | | |
