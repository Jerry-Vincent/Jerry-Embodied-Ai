# Phase 2: 核心工具（第3-4月）

> 目标：掌握 ROS2 和仿真平台，"让机器人动起来"

---

## ROS2 入门

### 为什么是 ROS2？
- 机器人开发的"操作系统"，连接感知、规划、控制各模块
- 当前最成熟的机器人生态
- 工业界和学术界广泛使用

### 推荐版本
**ROS 2 Humble Hawksbill** + **Ubuntu 22.04 Desktop**（长期支持）

### 核心概念

| 概念 | 说明 | 类比 |
|------|------|------|
| **节点（Node）** | 独立运行的进程 | 一个功能模块 |
| **话题（Topic）** | 节点间异步通信 | 广播频道 |
| **服务（Service）** | 节点间同步请求-响应 | 函数调用 |
| **动作（Action）** | 带反馈的长时任务 | 下载任务（可取消+进度） |

### 关键技能
- **TF 变换**：统一坐标系，让不同传感器数据在同一参考系下
- **MoveIt**：运动规划框架，IK 求解+碰撞检测+轨迹规划

### 学习资源
- ROS2 官方文档
- "古月居" B站 ROS2 教程
- "鱼香ROS" 中文系列

---

## 仿真平台

### 入门推荐：PyBullet
- pip install 即可使用，零配置
- Python API 简洁
- 适合快速原型验证

> 5 分钟就能跑起一个机械臂抓取的 demo。

### 进阶选择

| 平台 | 适合方向 | 特点 |
|------|----------|------|
| **MuJoCo** | 操作（Manipulation） | 物理精度高，robosuite/robomimic 生态 |
| **IsaacGym** | 运动（Locomotion） | GPU 并行训练，legged-gym |
| **Isaac Sim** | Sim2Real | 高保真渲染，ROS2 集成 |
| **SAPIEN** | 操作评测 | 铰接物体仿真，ManiSkill 基准 |
| **Habitat** | 导航（Navigation） | 真实 3D 扫描场景 |
| **Gazebo** | ROS 导航 | ROS 集成度最高 |

---

## 动手实践

### 实践 1：第一个 ROS2 节点
```python
# 创建一个发布"Hello Robot"消息的节点
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class HelloNode(Node):
    def __init__(self):
        super().__init__('hello_node')
        self.publisher = self.create_publisher(String, 'robot_topic', 10)
        self.timer = self.create_timer(1.0, self.publish_msg)

    def publish_msg(self):
        msg = String()
        msg.data = 'Hello Robot!'
        self.publisher.publish(msg)
        self.get_logger().info(f'Published: {msg.data}')

rclpy.init()
rclpy.spin(HelloNode())
```

### 实践 2：仿真中跑通一个 Pick & Place
1. 安装 PyBullet
2. 加载 UR5 机械臂模型
3. 控制末端移动到目标位置
4. 实现夹爪开合

---

## 本周检查清单

- [ ] 成功安装 Ubuntu 22.04 + ROS2 Humble
- [ ] 理解 ROS2 四种通信机制
- [ ] 能在仿真中控制机械臂运动
- [ ] 知道各仿真器的适用场景

---

> 上一篇：[[Phase1-基础筑基]] | 下一篇：[[Phase3-核心算法]] | 返回：[[../00-知识库主页|知识库主页]]
