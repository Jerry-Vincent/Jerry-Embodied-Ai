# ROS2 入门

> 机器人开发的"操作系统"——连接感知、规划、控制的桥梁

---

## 为什么是 ROS2？

- 机器人开发的标准平台
- 工业界和学术界广泛使用
- 让不同传感器、算法、执行器能互相通信

**推荐配置**：**ROS 2 Humble** + **Ubuntu 22.04 Desktop** + **双系统**

---

## 安装

```bash
# Ubuntu 22.04 上安装 ROS2 Humble
sudo apt update
sudo apt install ros-humble-desktop

# 设置环境
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

---

## 核心概念

### 节点（Node）
独立运行的进程，每个节点负责一个功能模块。

```python
import rclpy
from rclpy.node import Node

class MyNode(Node):
    def __init__(self):
        super().__init__('my_node')
```

### 话题（Topic）— 异步通信
节点间通过发布/订阅话题进行异步数据交换。

| 角色 | 操作 |
|------|------|
| Publisher | 向话题发送消息 |
| Subscriber | 从话题接收消息 |

```python
# 发布者
self.publisher = self.create_publisher(String, 'topic_name', 10)

# 订阅者
self.subscriber = self.create_subscription(String, 'topic_name', callback, 10)
```

### 服务（Service）— 同步请求-响应
类似函数调用，请求方等待响应方返回结果。

```python
# 服务端
self.srv = self.create_service(MySrv, 'service_name', callback)

# 客户端
self.cli = self.create_client(MySrv, 'service_name')
```

### 动作（Action）— 带反馈的长时任务
适合需要监控进度和可取消的任务（如导航、抓取）。

```
Goal → Feedback → Feedback → ... → Result
       ↓ Cancel 可以随时取消
```

---

## 关键工具

### TF 变换
统一坐标系，让不同传感器数据在同一参考系下。**理解 TF 是 ROS 开发的第一步**。

### MoveIt2
运动规划框架：
- 逆运动学（IK）求解
- 碰撞检测
- 轨迹规划

### RViz
ROS 可视化工具，实时显示：
- 机器人模型
- 传感器数据
- TF 变换
- 轨迹规划

### Gazebo
与 ROS2 集成的仿真器，适合移动机器人导航仿真。

---

## Hello World 示例

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class HelloNode(Node):
    def __init__(self):
        super().__init__('hello_robot')
        self.publisher = self.create_publisher(String, 'robot_speak', 10)
        self.timer = self.create_timer(1.0, self.speak)

    def speak(self):
        msg = String()
        msg.data = 'Hello Robot World!'
        self.publisher.publish(msg)
        self.get_logger().info('Published: "%s"' % msg.data)

def main():
    rclpy.init()
    rclpy.spin(HelloNode())

if __name__ == '__main__':
    main()
```

---

## 学习资源

| 资源 | 链接 |
|------|------|
| ROS2 官方文档 | [docs.ros.org](https://docs.ros.org/en/humble/) |
| ROS2 中文社区 | [ros2china.org](https://www.ros2china.org/) |
| 古月居 B 站教程 | B站搜索"古月居 ROS2" |
| 鱼香ROS | B站搜索"鱼香ROS" |
| ROS2 学习笔记 | [GitHub Pages](https://zhangzhiwei-zzw.github.io/ROS2%E5%AD%A6%E4%B9%A0/ROS2/) |

---

## 新人常见坑

1. **一定要用 Ubuntu Desktop！** WSL 跑不了可视化工具
2. **不要用虚拟机！** 性能太差，仿真跑不动
3. **版本要对齐！** Ubuntu 22.04 ↔ ROS2 Humble，别用错
4. **先学命令行操作**，再学 Python API

---

> 相关笔记：[[仿真平台对比]] | [[硬件平台]] | 返回：[[../00-知识库主页|知识库主页]]
