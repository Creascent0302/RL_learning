# 强化学习与多智能体强化学习学习路线 (含LLM应用)

## 1. 基础知识 (Foundations)
- ### 数学基础 (Math)
  - 线性代数 (Linear Algebra): 状态、动作空间表示
  - 微积分 (Calculus): 梯度下降与优化
  - 概率论与统计 (Probability & Statistics): 理解不确定性与期望
- ### 编程基础 (Programming)
  - Python: 主要的RL/ML编程语言
  - PyTorch / TensorFlow: 主流的深度学习框架
  - Transformers (Hugging Face): LLM实践必备库

## 2. 经典强化学习 (Classical RL)
- ### 核心概念 (Core Concepts)
  - **马尔可夫决策过程 (MDP)**
  - 探索与利用 (Exploration vs. Exploitation)
  - 价值函数 (V/Q-function) 与策略函数 (Policy)
  - **贝尔曼方程 (Bellman Equations)**
- ### 无模型学习 (Model-Free Learning)
  - 蒙特卡洛 (Monte Carlo) & 时序差分 (TD)
  - SARSA & Q-Learning

## 3. 深度强化学习 (Deep RL)
- ### (函数近似 - 用神经网络来近似价值/策略函数)
- ### 基于价值的方法 (Value-Based)
  - **Deep Q-Network (DQN)**
  - Double DQN, Dueling DQN, PER
- ### 基于策略的方法 (Policy-Based)
  - **策略梯度 (Policy Gradient - REINFORCE)**
  - **Actor-Critic (AC)** -> A2C, A3C
- ### 高级策略梯度 (Advanced Policy Gradient)
  - TRPO (Trust Region Policy Optimization)
  - **PPO (Proximal Policy Optimization)**: **RLHF 的核心算法**

## 4. 多智能体强化学习 (MARL)
- ### 基础理论 (Fundamentals)
  - 博弈论基础 (Game Theory)
  - **随机博弈 / 马尔可夫博弈 (Stochastic/Markov Games)**
- ### 学习范式 (Learning Paradigms)
  - **独立学习 (Independent Learners - IQL)**
  - **中心化训练与去中心化执行 (CTDE)**
    - VDN, **QMIX**
    - **MADDPG**, MAPPO

## 5. 应用：强化学习与大语言模型 (RL for LLMs)
- ### (在你掌握PPO之后学习)
- ### 核心思想: RLHF (Reinforcement Learning from Human Feedback)
  - 目标: 让LLM的输出更符合人类的偏好 (对齐 Alignment)
- ### RLHF 三步法
  - **第一步: 监督微调 (Supervised Fine-Tuning, SFT)**
    - 在高质量的"指令-回答"数据上微调基础模型
  - **第二步: 训练奖励模型 (Reward Modeling, RM)**
    - 人类对模型的多个输出进行排序
    - 训练一个模型来预测哪个输出会获得更高的"偏好"分数
  - **第三步: PPO强化学习微调**
    - **LLM作为策略 (Policy)**: 输入提示(state)，生成回答(action)
    - **奖励模型作为环境 (Environment)**: 为生成的回答打分(reward)
    - 使用PPO算法根据奖励来更新LLM的参数
    - **关键技巧**: 加入KL散度惩罚，防止模型偏离SFT模型太远
- ### 关键论文与工具
  - **InstructGPT 论文**: RLHF的开创性工作
  - **TRL (Transformer Reinforcement Learning)**: Hugging Face推出的RLHF工具库

## 6. 实践与进阶 (Practice & Advanced Topics)
- ### 必读经典 (Must-Read Book)
  - 《Reinforcement Learning: An Introduction》 (Sutton & Barto)
- ### 常用框架 (Frameworks)
  - **Stable Baselines3**: 单智能体RL
  - **RLlib**: 工业级RL (支持MARL)
  - **PettingZoo**: MARL环境
- ### 实践项目 (Project Ideas)
  - 经典控制 (OpenAI Gym)
  - 游戏 (Atari) & 机器人 (MuJoCo)
  - 多智能体 (PettingZoo)
  - **复现一个简单的RLHF流程**