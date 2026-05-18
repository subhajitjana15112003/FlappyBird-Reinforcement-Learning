# 🐦 Flappy Bird AI using Deep Q-Network (DQN)

A Deep Reinforcement Learning project where an AI agent learns to play Flappy Bird using the Deep Q-Network (DQN) algorithm implemented with PyTorch and Gymnasium.

---

## 🚀 Features

- Deep Q-Network (DQN) implementation
- Experience Replay Memory
- Target Network Synchronization
- Epsilon-Greedy Exploration Strategy
- PyTorch-based Neural Network
- Configurable Hyperparameters using YAML
- Human Play Mode using Keyboard Controls
- GPU/MPS/CPU Device Support

---

## 🧠 Technologies Used

- Python
- PyTorch
- Gymnasium
- flappy-bird-gymnasium
- PyGame
- NumPy
- PyYAML

---

## 📂 Project Structure

```bash
FlappyBird-RL-DQN/
│
├── agent.py                 # Main training/testing script
├── dqn.py                   # Deep Q-Network model
├── experience_replay.py     # Replay memory implementation
├── play_game.py             # Manual gameplay using keyboard
├── parameters.yaml          # Hyperparameters configuration
├── requirements.txt
├── README.md
│
├── runs/
│   ├── flappybirdv0.log     # Training logs
│   └── flappybirdv0.pt      # Saved trained model
```

---

## 🎯 Reinforcement Learning Concepts

This project uses:

### Deep Q-Network (DQN)
A neural network that approximates Q-values for selecting the best action.

### Experience Replay
Stores past experiences and samples random mini-batches for stable training.

### Target Network
A separate target network is used to stabilize learning.

### Epsilon-Greedy Strategy
Balances exploration and exploitation during training.

---

## ⚙️ Hyperparameters

```yaml
flappybirdv0:
  env_id: FlappyBird-v0
  epsilon_init: 1
  epsilon_min: 0.05
  epsilon_decay: 0.9995
  replay_memory_size: 200000
  mini_batch_size: 32
  network_sync_rate: 10
  alpha: 0.001
  gamma: 0.99
  reward_threshold: 1000
```

---

## 🧩 Neural Network Architecture

```python
Input Layer  →  Linear(state_dim → 256)
              →  ReLU Activation
              →  Linear(256 → action_dim)
```

---

## ▶️ Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/FlappyBird-RL-DQN.git
cd FlappyBird-RL-DQN
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🏋️ Training the Agent

```bash
python agent.py flappybirdv0 --train
```

During training:
- The agent explores the environment
- Stores experiences in replay memory
- Learns optimal actions using Q-learning
- Saves the best model automatically

---

## 🎮 Testing the Trained Model

```bash
python agent.py flappybirdv0
```

The trained AI agent will play Flappy Bird automatically.

---

## ⌨️ Manual Gameplay

```bash
python play_game.py
```

Controls:
- Press `SPACE` to flap

---

## 🖥️ Device Support

The project automatically detects available hardware:

- CUDA (NVIDIA GPU)
- Apple Metal Performance Shader (MPS)
- CPU

```python
if torch.backends.mps.is_available():
    device = "mps"
elif torch.cuda.is_available():
    device = "cuda"
else:
    device = "cpu"
```

---

## 📈 Future Improvements

- Double DQN
- Dueling DQN
- Prioritized Experience Replay
- Model Evaluation Graphs
- TensorBoard Integration
- PPO/A2C Implementations

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork this repository and improve the project.

---

## 📜 License

This project is open-source and available under the MIT License.

---

## 👨‍💻 Author

Subhajit Jana

- B.Tech CSE (AI & ML)
- Deep Learning & Reinforcement Learning Enthusiast
