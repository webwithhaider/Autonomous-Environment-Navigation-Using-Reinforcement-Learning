
# 🤖 Autonomous Environment Navigation Using Reinforcement Learning

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.13-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Reinforcement-Learning-orange" />
  <img src="https://img.shields.io/badge/Stable--Baselines3-PPO%20%7C%20DQN-green" />
  <img src="https://img.shields.io/badge/Environment-Gymnasium-purple" />
</p>

## 📌 Project Overview

This project implements an intelligent autonomous navigation system using Reinforcement Learning (RL). A virtual robot learns to navigate through a 2D grid environment, avoid obstacles, and reach its target destination.

The system uses Q-Learning, Proximal Policy Optimization (PPO), and Deep Q-Network (DQN) to learn optimal navigation strategies through rewards and penalties.

## 🎯 Project Objectives

- 🤖 Develop an autonomous navigation agent.
- 🧠 Train agents using Reinforcement Learning.
- 🧱 Avoid obstacles and prevent collisions.
- 🎯 Find optimal paths to reach the destination.
- 📊 Compare PPO, DQN, and Q-Learning algorithms.
- 🔄 Test performance in randomly generated environments.

## ⚙️ Environment Details

| Component | Description |
|---|---|
| Environment | 2D Grid (8×8) |
| Actions | Up, Down, Left, Right |
| Obstacles | Randomly generated |
| Observation | Local 5×5 view, goal direction, visited cells |
| Goal Reward | +10 |
| Collision Penalty | -0.75 |
| Step Penalty | -0.1 |
| Revisiting Penalty | -0.2 |

## 🧠 Reinforcement Learning Algorithms

### 1. Q-Learning
A traditional reinforcement learning algorithm used as a baseline. It learns navigation on a fixed map using a Q-table.

### 2. PPO (Proximal Policy Optimization)
A policy-gradient algorithm that learns navigation strategies across randomly generated maps.

### 3. DQN (Deep Q-Network)
A deep reinforcement learning algorithm that uses a neural network to learn action values and improve navigation decisions.

## 🛠️ Technologies & Libraries

| Library | Purpose |
|---|---|
| 🐍 Python | Main programming language |
| 🔢 NumPy | Numerical computations and arrays |
| 📊 Matplotlib | Training graphs and visualizations |
| 🎮 Gymnasium | Custom navigation environment |
| 🧠 Stable-Baselines3 | PPO and DQN implementations |
| 📦 Collections (deque) | Breadth-first search for map validation |
| 🎬 Matplotlib Animation | Robot navigation visualization |
| 📓 Google Colab / Jupyter | Development and execution environment |

## 📈 Performance Results

### PPO vs Random Agent

| Metric | Random Agent | PPO |
|---|---:|---:|
| Success Rate | 29.8% | 97.4% |
| Collisions/Episode | 12.90 | 0.12 |
| Steps to Goal | 23.7 | 6.0 |

### DQN vs PPO on Harder Maps

| Obstacles | PPO Success | DQN Success |
|---|---:|---:|
| 10 | 97.0% | 99.6% |
| 15 | 91.8% | 96.8% |
| 20 | 87.6% | 93.4% |

**🏆 Best Result:** DQN achieved a 99.6% success rate on maps containing 10 obstacles.

## 📊 Visualizations

The project generates:
- 📈 Training reward curves.
- 📉 Algorithm performance comparisons.
- 🗺️ Robot navigation paths.
- 🎬 Animated demonstrations.
- 📊 Success rate vs environment difficulty.

## 🚀 Installation

Install the required libraries:

```bash
pip install numpy matplotlib gymnasium stable-baselines3
```

## ▶️ How to Run

1. Open the project notebook in Google Colab.
2. Install the required dependencies.
3. Select a CPU runtime.
4. Run all notebook cells.
5. Train the Q-Learning, PPO, and DQN agents.
6. Evaluate performance on new environments.
7. View navigation animations and comparison graphs.

## 📂 Project Structure

```text
Autonomous-Environment-Navigation/
│
├── RL_Navigation.ipynb
├── README.md
└── ppo_navigation.zip
```

## 🔮 Future Improvements

- 🌍 Extend navigation to larger environments.
- 🚗 Implement real-time robot navigation.
- 📷 Integrate computer vision for obstacle detection.
- 🧠 Experiment with advanced RL algorithms.
- 🗺️ Develop 3D autonomous navigation.

## 👨‍💻 Author

**Haider Ali**

AI Developer | Web Developer

---

⭐ If you find this project interesting, don't forget to star the repository!
