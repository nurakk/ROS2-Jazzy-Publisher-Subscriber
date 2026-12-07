# EXP 01 – Implementation of Publisher and Subscriber Nodes Using Python in ROS 2 Jazzy

## 1. Aim

To implement Publisher and Subscriber nodes using Python in ROS 2 Jazzy and establish communication between two nodes through a common ROS 2 topic.

## 2. Description

This experiment demonstrates the fundamental communication mechanism of Robot Operating System 2 (ROS 2) using the Publisher–Subscriber architecture.

The Publisher node periodically generates string messages and publishes them to a topic named `/topic`. The Subscriber node subscribes to the same topic, receives the published messages, and displays them in the terminal.

The experiment is implemented using Python and the `rclpy` client library.

## 3. Software Requirements

| Component | Specification |
|---|---|
| Operating System | Ubuntu 24.04 LTS |
| ROS Distribution | ROS 2 Jazzy |
| Programming Language | Python 3 |
| Client Library | rclpy |
| Message Package | std_msgs |
| Build System | Colcon |
| Package Build Type | ament_python |

## 4. ROS 2 Architecture

The experiment consists of two ROS 2 nodes:

1. **Publisher Node:** Generates and transmits string messages.
2. **Subscriber Node:** Receives and displays the published messages.

Both nodes communicate through a common topic called `/topic`.

**Communication Flow:**

Publisher Node → `/topic` → Subscriber Node

**Message Type:** `std_msgs/msg/String`

## 5. Workspace and Package Information

| Component | Name |
|---|---|
| Workspace | exp1 |
| Package | nura |
| Publisher Python File | pub.py |
| Subscriber Python File | sub.py |
| Publisher Executable | publisher |
| Subscriber Executable | subscriber |
| Topic Name | /topic |

## 6. Procedure

### Step 1: Source ROS 2 Jazzy

Open a terminal and execute:

```bash
source /opt/ros/jazzy/setup.bash
```

### Step 2: Create ROS 2 Workspace

```bash
mkdir -p ~/exp1/src
```

### Step 3: Navigate to Workspace Source Directory

```bash
cd ~/exp1/src
```

### Step 4: Create Python Package

Create a ROS 2 Python package named `nura` with the required dependencies.

```bash
ros2 pkg create nura --build-type ament_python --dependencies rclpy std_msgs
```

### Step 5: Navigate to Package Directory

```bash
cd ~/exp1/src/nura
```

### Step 6: Implement Publisher Node

Create the Publisher Python file.

```bash
nano nura/pub.py
```

Insert the following Python program:

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String


class PublisherNode(Node):

    def __init__(self):
        super().__init__('publisher_node')

        self.publisher = self.create_publisher(
            String, 'topic', 10)

        self.timer = self.create_timer(
            1.0, self.publish_message)

        self.count = 0

    def publish_message(self):
        msg = String()
        msg.data = f'Hello ROS 2 Jazzy: {self.count}'

        self.publisher.publish(msg)

        self.get_logger().info(
            f'Publishing: {msg.data}')

        self.count += 1


def main(args=None):
    rclpy.init(args=args)

    node = PublisherNode()

    rclpy.spin(node)

    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

Save the file using `Ctrl + O`, press Enter, and exit using `Ctrl + X`.

### Step 7: Implement Subscriber Node

Create the Subscriber Python file.

```bash
nano nura/sub.py
```

Insert the following Python program:

```python
import rclpy
from rclpy.node import Node
from std_msgs.msg import String


class SubscriberNode(Node):

    def __init__(self):
        super().__init__('subscriber_node')

        self.subscription = self.create_subscription(
            String,
            'topic',
            self.listener_callback,
            10
        )

    def listener_callback(self, msg):
        self.get_logger().info(
            f'Received: {msg.data}')


def main(args=None):
    rclpy.init(args=args)

    node = SubscriberNode()

    rclpy.spin(node)

    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

Save and exit the editor.

### Step 8: Configure setup.py

Open the setup.py file.

```bash
nano setup.py
```

Replace the existing contents with:

```python
from setuptools import find_packages, setup

package_name = 'nura'

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(exclude=['test']),
    data_files=[
        ('share/ament_index/resource_index/packages',
            ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='arun',
    maintainer_email='arun@example.com',
    description='ROS 2 Publisher and Subscriber Experiment',
    license='Apache-2.0',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            'publisher = nura.pub:main',
            'subscriber = nura.sub:main',
        ],
    },
)
```

The `entry_points` section registers the Publisher and Subscriber executables, allowing them to be launched using the `ros2 run` command.

Save and exit.

### Step 9: Configure setup.cfg

```bash
nano setup.cfg
```

Insert:

```ini
[develop]
script_dir=$base/lib/nura

[install]
install_scripts=$base/lib/nura
```

Save and exit.

### Step 10: Verify package dependencies

Open the package.xml file.

```bash
nano package.xml
```

Ensure the following dependencies are present:

```xml
<exec_depend>rclpy</exec_depend>
<exec_depend>std_msgs</exec_depend>
```

Save and exit.

### Step 11: Create Python Initialization File

```bash
touch nura/__init__.py
```

### Step 12: Build the Package

Navigate to the workspace directory.

```bash
cd ~/exp1
```

Build the package using Colcon.

```bash
colcon build --packages-select nura
```

Expected output:

```text
Summary: 1 package finished
```

### Step 13: Source the Workspace

```bash
source install/setup.bash
```

## 7. Execution

### Step 14: Execute Publisher Node

Open Terminal 1.

Source ROS 2 Jazzy and the workspace:

```bash
source /opt/ros/jazzy/setup.bash
cd ~/exp1
source install/setup.bash
```

Execute the Publisher:

```bash
ros2 run nura publisher
```

Expected output:

```text
[INFO] Publishing: Hello ROS 2 Jazzy: 0
[INFO] Publishing: Hello ROS 2 Jazzy: 1
[INFO] Publishing: Hello ROS 2 Jazzy: 2
```

The Publisher continuously transmits messages at one-second intervals.

### Step 15: Execute Subscriber Node

Open Terminal 2.

Source ROS 2 Jazzy and the workspace:

```bash
source /opt/ros/jazzy/setup.bash
cd ~/exp1
source install/setup.bash
```

Execute the Subscriber:

```bash
ros2 run nura subscriber
```

Expected output:

```text
[INFO] Received: Hello ROS 2 Jazzy: 0
[INFO] Received: Hello ROS 2 Jazzy: 1
[INFO] Received: Hello ROS 2 Jazzy: 2
```

The Subscriber receives and displays the messages transmitted by the Publisher.

## 8. Verification of ROS 2 Communication

Open Terminal 3.

Source ROS 2 Jazzy:

```bash
source /opt/ros/jazzy/setup.bash
```

### Verify Active Nodes

```bash
ros2 node list
```

Expected output:

```text
/publisher_node
/subscriber_node
```

### Verify Available Topics

```bash
ros2 topic list
```

Expected output includes:

```text
/parameter_events
/rosout
/topic
```

### Verify Topic Information

```bash
ros2 topic info /topic
```

Expected output:

```text
Type: std_msgs/msg/String
Publisher count: 1
Subscription count: 1
```

### Monitor Topic Messages

```bash
ros2 topic echo /topic
```

Expected output:

```text
data: Hello ROS 2 Jazzy: 0
---
data: Hello ROS 2 Jazzy: 1
---
data: Hello ROS 2 Jazzy: 2
---
```

## 9. Expected Result

The Publisher and Subscriber nodes are successfully implemented using Python in ROS 2 Jazzy.

The Publisher transmits string messages through the `/topic` topic, and the Subscriber successfully receives and displays those messages.

## 10. Learning Outcomes

After completing this experiment, students will be able to:

1. Understand the basic architecture of ROS 2.
2. Create ROS 2 Python packages using `ament_python`.
3. Implement Publisher and Subscriber nodes.
4. Understand topic-based communication.
5. Work with ROS 2 message types.
6. Build and execute ROS 2 applications using Colcon.
7. Verify node and topic communication using ROS 2 CLI commands.

## 11. Troubleshooting

**Problem: `ros2: command not found`**

Solution:

```bash
source /opt/ros/jazzy/setup.bash
```

**Problem: `Package 'nura' not found`**

Solution:

```bash
cd ~/exp1
colcon build --packages-select nura
source install/setup.bash
```

**Problem: Subscriber does not receive messages**

Check whether both nodes are running and verify the topic:

```bash
ros2 topic info /topic
```

Ensure that both nodes use the same ROS domain and compatible ROS middleware configuration.

## 12. Author

**Arun Kumar K**

Assistant Professor  
Department of Robotics and Automation

## 13. License

This project is distributed under the MIT License.
