# Reinforcement Learning using Q-Learning in CartPole

## Overview

This project demonstrates the implementation of a Reinforcement Learning agent using the Q-Learning algorithm in the CartPole environment provided by Gymnasium.

The objective is to train an intelligent agent that learns how to balance a pole on a moving cart by interacting with the environment and maximizing its cumulative reward.

The project explores fundamental Reinforcement Learning concepts such as state discretization, exploration vs exploitation, Q-value updates and reward-based learning.

## Objectives

- Understand the fundamentals of Reinforcement Learning.
- Implement Q-Learning from scratch.
- Create and manage a Q-table.
- Understand state discretization.
- Apply the Epsilon-Greedy strategy.
- Train an agent through repeated interactions.
- Monitor learning progress using reward graphs.
- Evaluate the trained agent's performance.

## Technologies Used

- Python
- NumPy
- Matplotlib
- Seaborn
- Gymnasium
- Jupyter Notebook

## Environment

**CartPole-v1 (Gymnasium)**

CartPole is a classic Reinforcement Learning environment where an agent must balance a pole attached to a moving cart.

### State Space

The environment provides four continuous state variables:

- Cart Position
- Cart Velocity
- Pole Angle
- Pole Angular Velocity

### Action Space

The agent has two possible actions:

- 0: Push cart to the left
- 1: Push cart to the right

### Reward

The agent receives a reward for every successful timestep that the pole remains balanced.

The objective is to maximize the total reward over each episode.

## Project Workflow

### 1. Environment Setup

- Installed Gymnasium.
- Created the CartPole-v1 environment.
- Reset the environment.
- Observed the initial state.
- Checked the available actions.

### 2. State Discretization

Since Q-Learning uses a Q-table, continuous state values need to be converted into discrete states.

Implemented state discretization using:

- NumPy
- np.linspace()
- np.digitize()
- np.clip()

The four state variables are divided into discrete bins.

This allows the agent to store and update Q-values for different combinations of states and actions.

### 3. Q-Table Initialization

Created a Q-table using NumPy.

Each state-action combination stores a Q-value representing the expected future reward of taking a particular action.

### 4. Q-Learning Algorithm

Implemented the Q-Learning algorithm from scratch.

The Q-value update formula is:

Q(s,a) = Q(s,a) + α [r + γ max Q(s',a') - Q(s,a)]

Where:

- Q(s,a): Current Q-value
- α: Learning Rate
- γ: Discount Factor
- r: Immediate Reward
- s': Next State
- a': Next Action

### 5. Exploration vs Exploitation

Implemented the Epsilon-Greedy strategy.

- Exploration: The agent randomly selects an action.
- Exploitation: The agent selects the action with the highest Q-value.

Training configuration:

- Learning Rate: 0.1
- Discount Factor: 0.99
- Initial Epsilon: 1.0
- Minimum Epsilon: 0.02
- Epsilon Decay: 0.995
- Training Episodes: 1000
- Maximum Steps per Episode: 500

Epsilon gradually decreases during training, allowing the agent to move from exploration towards exploitation.

### 6. Agent Training

The agent interacts with the CartPole environment over 1000 episodes.

During each episode:

- The environment is reset.
- The current state is discretized.
- An action is selected using Epsilon-Greedy.
- The environment returns the next state and reward.
- The Q-table is updated.
- The episode continues until termination or truncation.

The reward from each episode is stored to analyze learning progress.

### 7. Training Performance Visualization

Created visualizations to understand how the agent improves during training.

Graphs include:

- Episode Reward
- 50-Episode Moving Average
- Reward Distribution
- Epsilon Decay
- Average Reward by Training Phase

These visualizations help track the agent's learning behavior.

### 8. Agent Evaluation

After training, the agent is evaluated over 10 independent episodes.

During evaluation:

- The trained Q-table is used.
- The agent selects actions based on maximum Q-values.
- No random exploration is performed.
- Total reward is recorded for each episode.

The average evaluation reward is calculated to understand the agent's performance.

### 9. Training vs Evaluation Comparison

Compared the average reward of the final 100 training episodes with the average reward obtained during evaluation.

This helps understand how well the trained agent performs on new environment episodes.

## Visualizations

The notebook includes:

- CartPole initial state
- Episode reward graph
- Moving average reward
- Reward distribution histogram
- Epsilon decay graph
- Average reward by training phase
- Evaluation reward comparison
- Training vs evaluation performance

## Installation and Setup

Clone the repository:

```bash
git clone <repository-url>
```

Navigate to the project directory:

```bash
cd <repository-folder>
```

Install the required libraries:

```bash
pip install gymnasium numpy matplotlib seaborn jupyter
```

## Running the Project

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open the CartPole notebook and execute the cells sequentially.

## Key Learnings

- Understanding Reinforcement Learning fundamentals.
- Implementing Q-Learning without using pre-built RL agents.
- Understanding states, actions and rewards.
- Learning how Q-tables work.
- Applying state discretization to continuous environments.
- Understanding exploration and exploitation.
- Implementing the Epsilon-Greedy strategy.
- Understanding the Q-value update equation.
- Evaluating an agent using cumulative rewards.
- Visualizing training progress and learning performance.

## Conclusion

This project provides practical experience with Reinforcement Learning by implementing a Q-Learning agent in the CartPole environment.

It demonstrates how an agent can learn through trial and error, update its knowledge using rewards and gradually improve its decision-making ability.

The project also highlights the importance of state discretization, exploration strategies and reward-based evaluation in Reinforcement Learning.

---

**Author:** Ayush Pal


**Tools:** Python | NumPy | Gymnasium | Matplotlib | Seaborn
