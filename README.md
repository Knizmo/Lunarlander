# eventhorizon

A reinforcement learning agent that learns to land a spaceship on the moon.

## The challenge

[LunarLander](https://gymnasium.farama.org/environments/box2d/lunar_lander/) is a physics game from Gymnasium.
A lander falls toward the moon, and the agent controls its engines to bring it down gently between two flags.

| | |
|---|---|
| **Observation** | 8 numbers: position, speed, angle, angular speed, and whether each leg touches the ground |
| **Actions** | 4: do nothing, fire left engine, fire main engine, fire right engine |
| **Reward** | Points for moving toward the pad and landing softly, penalties for crashing, tilting and using fuel |

## Goal

Solve `LunarLander-v3`: an average score of **200 or more over 100 episodes**.

## Roadmap

| # | Milestone | Outcome |
|---|---|---|
| 0 | Foundations | Core reinforcement learning concepts |
| 1 | Setup & first contact | Environment running, observations and rewards understood |
| 2 | First trained agent | A PPO agent trained, evaluated, saved and recorded |
| 3 | Experiments | Algorithms and settings compared |
| 4 | Going deeper | Algorithms implemented from scratch |

Each milestone is tracked as GitHub issues.

## Algorithms

- **PPO**: main algorithm
- **DQN**: value-based comparison
- **A2C**: simpler actor-critic baseline
- **SAC / TD3**: continuous version of LunarLander
- **Q-learning** and **REINFORCE**: from-scratch implementations

## Tools

- [Gymnasium](https://gymnasium.farama.org/): environment
- [Stable-Baselines3](https://stable-baselines3.readthedocs.io/): RL algorithms
- [TensorBoard](https://www.tensorflow.org/tensorboard): training metrics
- [PyTorch](https://pytorch.org/): from-scratch implementations

## Resources

- [Hugging Face Deep RL Course](https://huggingface.co/learn/deep-rl-course)
- [Stable-Baselines3: RL Tips and Tricks](https://stable-baselines3.readthedocs.io/en/master/guide/rl_tips.html)
- [RL Baselines3 Zoo](https://github.com/DLR-RM/rl-baselines3-zoo)
- [OpenAI Spinning Up](https://spinningup.openai.com/)
- [Sutton & Barto: Reinforcement Learning, An Introduction](http://incompleteideas.net/book/the-book-2nd.html)

## Results

| Algorithm | Timesteps | Mean reward (100 episodes) | Solved |
|---|---|---|---|
| Random agent | | | No |
| PPO | | | |
