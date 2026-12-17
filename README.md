# eventhorizon

> The point of no return: once you start learning machine learning, there's no going back.

Teaching an AI agent to land a spaceship on the moon with **reinforcement learning**, and learning machine learning by building it myself.

## The challenge

[LunarLander](https://gymnasium.farama.org/environments/box2d/lunar_lander/) is a small physics game from Gymnasium.
A lander falls toward the moon, and the agent controls its engines to bring it down gently between two flags.

| | |
|---|---|
| **What the agent sees** | 8 numbers: position, speed, angle, angular speed, and whether each leg touches the ground |
| **What the agent can do** | 4 actions: do nothing, fire left engine, fire main engine, fire right engine |
| **How it's scored** | Points for moving toward the pad and landing softly, penalties for crashing, tilting and using fuel |

## Goal

Train an agent that **solves** `LunarLander-v3`: an average score of **200 or more over 100 episodes**.

## Rules I follow

- I write every line of code myself.
- I understand *why* something works before moving on.
- Every experiment gets written down: what I changed, what happened, what I learned.

## Roadmap

The work is split into milestones. Each one is a set of GitHub issues: open them in order.

| # | Milestone | What I'll be able to do |
|---|---|---|
| 0 | Foundations | Explain the core ideas of reinforcement learning |
| 1 | Setup & first contact | Run LunarLander and understand what the agent sees |
| 2 | First trained agent | Train, evaluate, save and watch a PPO agent that lands |
| 3 | Experiments | Compare algorithms and settings like a scientist |
| 4 | Going deeper | Build the algorithms myself, without a library |

## Algorithms

- **PPO**: main algorithm (stable, beginner-friendly)
- **DQN**: to compare against PPO
- **A2C**: simpler, faster, less stable
- **SAC / TD3**: for the continuous version of LunarLander
- **Q-learning (table)** and **REINFORCE**: the basics, to understand how it all works inside

## Tools

- [Gymnasium](https://gymnasium.farama.org/): the LunarLander environment
- [Stable-Baselines3](https://stable-baselines3.readthedocs.io/): ready-made RL algorithms
- [TensorBoard](https://www.tensorflow.org/tensorboard): watching training progress
- [PyTorch](https://pytorch.org/): for building algorithms from scratch

## Resources

- [Hugging Face Deep RL Course](https://huggingface.co/learn/deep-rl-course): Unit 1 is LunarLander
- [Stable-Baselines3: RL Tips and Tricks](https://stable-baselines3.readthedocs.io/en/master/guide/rl_tips.html)
- [RL Baselines3 Zoo](https://github.com/DLR-RM/rl-baselines3-zoo): tuned settings
- [OpenAI Spinning Up](https://spinningup.openai.com/): how the algorithms work
- [Sutton & Barto: Reinforcement Learning, An Introduction](http://incompleteideas.net/book/the-book-2nd.html): free book

## Results

| Algorithm | Timesteps | Mean reward (100 episodes) | Solved? |
|---|---|---|---|
| Random agent | | | No |
| PPO | | | |

## Learning log

| Date | What I did | Best mean reward | What I learned |
|---|---|---|---|
| | | | |
