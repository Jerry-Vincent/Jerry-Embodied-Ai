# Phase 3: 核心算法精进（第5-7月）

> 目标：深入具身智能核心算法——为机器人打造强大"大脑"

---

## 计算机视觉基础

### 目标检测
- YOLO 系列：实时检测，工业界首选
- 动手：用 PyTorch 训练一个简单的目标检测模型

### 语义分割
- U-Net：经典分割架构
- 理解 encoder-decoder 结构

### 核心概念
- **CNN**：卷积神经网络，视觉基础
- **ViT（Vision Transformer）**：现代视觉统一架构
- **CLIP**：理解图文对齐原理

---

## 强化学习（RL）

### 基本框架
```
Agent → Action → Environment → Reward + Next State → Agent
```

### 核心概念
| 概念 | 说明 |
|------|------|
| **MDP** | 马尔可夫决策过程，RL的数学模型 |
| **策略（Policy）** | 状态 → 动作的映射 |
| **奖励（Reward）** | 行为好坏的标量信号 |
| **价值函数** | 预测未来累积奖励 |

### 关键算法
| 算法 | 特点 | 适用场景 |
|------|------|----------|
| **PPO** | 稳定、易调参 | 运动控制、操作 |
| **SAC** | 最大熵、探索强 | 连续控制 |

**推荐资源**：
- OpenAI Spinning Up（代码+文档一体）
- Stable Baselines3（RL 实践库）

---

## 操作策略学习（核心）

### ACT（Action Chunking with Transformers）
- **核心创新**：一次预测未来多步动作（而非逐步）
- **架构**：Transformer + CVAE
- **来源**：Stanford ALOHA 项目

> 写字时你不会一个笔画一个笔画地规划，而是一次写完一个字——ACT 就是这种"一次写一个动作块"的思路。

### Diffusion Policy
- **核心创新**：用扩散模型生成动作序列
- **优势**：天然支持多模态动作分布（同一观测下有多种合理动作）

> 开一扇门可以推也可以拉——Diffusion Policy 能同时学到这两种方式。

### VLA 模型
- **VLA** = Vision（视觉）+ Language（语言）+ Action（动作）
- 端到端模型：图像+语言指令 → 直接输出动作

| 模型 | 机构 | 核心贡献 |
|------|------|----------|
| RT-1 | Google | 首个大规模 VLA |
| RT-2 | Google | 融合 VLM 知识 |
| OpenVLA | Stanford | 开源 VLA |
| π0 | Physical Intelligence | 流匹配生成动作 |

---

## LLM + 机器人

### 核心范式
| 方法 | 原理 | 代表工作 |
|------|------|----------|
| LLM 作为规划器 | LLM 将指令分解为子任务 | SayCan |
| 代码即策略 | LLM 生成 Python 代码 | Code as Policy |
| 多模态 LLM | 视觉+语言→规划 | PaLM-E |

### 动手项目
用 GPT API 实现一个简单任务规划器：
- 输入："帮我拿桌上的杯子"
- 输出：step1: find("cup") → step2: move_to("cup") → step3: grasp()

---

## 学习路径建议

```
视觉感知（2周） → RL基础（2周） → ACT/DP复现（4周） → VLA理解（2周）
```

1. 先跑通 ACT 或 Diffusion Policy 的 GitHub 代码
2. 理解训练流程：数据收集 → 训练 → 评估 → 可视化
3. 再读论文，重点看方法部分
4. 尝试修改超参数或模型结构，观察效果变化

---

## 本周检查清单

- [ ] 能训练一个简单的目标检测模型
- [ ] 理解 PPO/SAC 的算法流程
- [ ] 成功复现 ACT 或 Diffusion Policy
- [ ] 理解 SayCan 的 Say + Can 机制
- [ ] 知道 RT-2 和其他 VLA 模型的区别

---

> 上一篇：[[Phase2-核心工具]] | 下一篇：[[Phase4-项目实战]] | 返回：[[../00-知识库主页|知识库主页]]
