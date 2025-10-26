# DQN GridWorld Project

This project implements a **Deep Q-Network (DQN)** agent to learn optimal navigation in a custom 3×4 **GridWorld** environment built using Gym and Pygame.

## 🔧 Environment Setup
- Python 3.10+
- Libraries: `gymnasium`, `pygame`, `numpy`, `matplotlib`, `torch`

## ⚙️ Hyperparameters
- Learning Rate: `1e-3`
- Target Update Frequency: `100`
- Network Layers: `128 → 128 → 64`
- γ (Discount Factor): `0.99`
- Batch Size: `64`

## 📊 Results
- Convergence: ~400–500 episodes  
- Average Test Reward: **0.786**
- Success Rate: **100% (20/20 episodes)**

![Learning Curve](Images/Final.png)

## 🧠 Conclusion
The tuned 3-layer DQN with higher learning rate demonstrated the best performance, achieving fast and stable convergence.
