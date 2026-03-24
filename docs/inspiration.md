# Carokia Robotics — Inspiration Catalog

A comprehensive catalog of 70+ open-source robotics projects that inspire and inform the work at Carokia Robotics. Organized across 15 domains — from walking quadrupeds to Rust LLM integration — this is the starting point for exploring proven approaches to every subsystem Carokia touches.

---

## Table of Contents

1. [Walking / Legged Robots](#1-walking--legged-robots)
2. [Humanoid Robots](#2-humanoid-robots)
3. [Flying Robots](#3-flying-robots)
4. [Underwater Robots](#4-underwater-robots)
5. [Arms & Hands](#5-arms--hands)
6. [AI-Powered Robots](#6-ai-powered-robots)
7. [Security / Patrol](#7-security--patrol)
8. [Mobile Platforms](#8-mobile-platforms)
9. [Simulation](#9-simulation)
10. [Swarm / Multi-Robot](#10-swarm--multi-robot)
11. [Robot Middleware & OS](#11-robot-middleware--os)
12. [AI/ML for Robotics](#12-aiml-for-robotics)
13. [Rust Robotics Ecosystem](#13-rust-robotics-ecosystem)
14. [Rust LLM Integration](#14-rust-llm-integration)
15. [Hardware / Electronics](#15-hardware--electronics)
16. [Datasets & Research](#16-datasets--research)
17. [Mapping to Carokia](#mapping-to-carokia)

---

## 1. Walking / Legged Robots

| Project | URL | What It Is | Carokia Relevance |
|---------|-----|------------|-------------------|
| Stanford Pupper | [GitHub](https://github.com/stanfordroboticsclub/StanfordQuadruped) | Affordable quadruped robot dog with 8 servo-driven joints and a Raspberry Pi brain. | Low-cost walking platform reference for Carokia's quadruped locomotion research. |
| Mini Pupper | [GitHub](https://github.com/Tiryoh/MiniPupper-QuadrupedRobot) | 12-DOF mini robot dog with ROS/ROS 2 support and open mechanical design. | Compact 12-DOF design with ROS 2 integration — directly applicable to Carokia's small-form walker. |
| Stanford Doggo | [GitHub](https://github.com/Nate711/StanfordDoggoProject) | Jumping quadruped capable of dynamic maneuvers with quasi-direct-drive actuators. | Dynamic jumping and high-bandwidth actuator design relevant to agile Carokia locomotion. |
| OpenCat / Bittle | [GitHub](https://github.com/PetoiCamp/OpenCat) | Arduino-based quadruped robot with intuitive gait programming and low-cost BOM. | Simple, accessible gait engine on commodity hardware — good reference for entry-level Carokia walkers. |
| SpotMicro | [GitLab](https://gitlab.com/public-open-source/spotmicroai) | Open-source Spot-inspired quadruped with 3D-printed body and servo-driven legs. | Community-proven quadruped design with extensive build documentation. |
| MIT Mini Cheetah | [GitHub](https://github.com/mit-biomimetics/Cheetah-Software) | Dynamic quadruped with high-torque actuators capable of backflips and fast locomotion. | State-of-the-art dynamic locomotion control and actuator design from MIT's biomimetics lab. |
| CHAMP | [GitHub](https://github.com/chvmp/champ) | Multi-robot quadruped framework supporting various leg configurations and ROS integration. | Configurable quadruped framework that Carokia can use to test multiple leg geometries. |
| ODRI Solo | [GitHub](https://github.com/open-dynamic-robot-initiative) | Torque-controlled quadruped with brushless quasi-direct-drive actuators for research. | Best-in-class open-source torque-controlled actuator design for Carokia's dynamic walking. |
| Upkie | [GitHub](https://github.com/upkie/upkie) | Wheeled biped balancing robot running real-time control on a Raspberry Pi. | Compact balancing platform demonstrating real-time control on embedded Linux. |
| DOGZILLA | [GitHub](https://github.com/YahboomTechnology/DOGZILLA) | AI robot dog with ROS 2 support, camera, and LiDAR integration. | Full-featured AI quadruped with ROS 2 — reference for Carokia's sensor-equipped walkers. |

---

## 2. Humanoid Robots

| Project | URL | What It Is | Carokia Relevance |
|---------|-----|------------|-------------------|
| InMoov | [inmoov.fr](https://inmoov.fr/) | Life-size 3D-printed humanoid robot with articulated hands, arms, and torso. | Reference platform for 3D-printed humanoid limb design and servo-driven joint architectures. |
| Poppy Humanoid | [GitHub](https://github.com/poppy-project/poppy-humanoid) | 25-DOF modular research humanoid built around Dynamixel actuators and a Python API. | Clean modular approach to humanoid assembly and high-level motor abstraction layer. |

---

## 3. Flying Robots

| Project | URL | What It Is | Carokia Relevance |
|---------|-----|------------|-------------------|
| ArduPilot | [GitHub](https://github.com/ArduPilot/ardupilot) | Mature multi-vehicle autopilot supporting multi-rotor, fixed-wing, rover, and submarine. | Proven flight controller codebase and sensor-fusion pipeline for Carokia aerial platforms. |
| PX4 | [GitHub](https://github.com/PX4/PX4-Autopilot) | Professional flight stack with modular uORB message bus, EKF2 estimator, and MAVLink. | Clean modular architecture and battle-tested EKF informing Carokia's state estimation. |
| Crazyflie | [GitHub](https://github.com/bitcraze/crazyflie-firmware) | Nano quadcopter platform designed for swarm research and indoor flight experiments. | Ultra-lightweight flight platform for Carokia's micro-drone and swarm research. |
| GAAS | [GitHub](https://github.com/generalized-intelligence/GAAS) | Autonomous VTOL framework with SLAM, path planning, and obstacle avoidance. | Full autonomy stack for VTOL — SLAM and planning modules applicable to Carokia flyers. |
| MiniHawk VTOL | [GitHub](https://github.com/StephenCarlson/MiniHawk-VTOL) | 3D-printed VTOL aircraft with transition flight capability. | Open VTOL airframe design for Carokia's hybrid fixed-wing/multirotor platforms. |

---

## 4. Underwater Robots

| Project | URL | What It Is | Carokia Relevance |
|---------|-----|------------|-------------------|
| BlueROV2 / ArduSub | [bluerobotics.com](https://bluerobotics.com) / [ardusub.com](https://ardusub.com) | Modular ROV with vectored thrusters, 300m+ depth rating, and open-source software. | Gold-standard open-source ROV — mechanical layout, thruster config, and enclosure design. |
| OpenROV | [GitHub](https://github.com/OpenROV) | Browser-controlled underwater robot with low-cost construction and web-based telemetry. | Accessible ROV with web-based control — reference for Carokia's browser-based underwater UI. |

---

## 5. Arms & Hands

| Project | URL | What It Is | Carokia Relevance |
|---------|-----|------------|-------------------|
| PAROL6 | [GitHub](https://github.com/PCrnjak/PAROL6-Desktop-robot-arm) | 6-DOF 3D-printed desktop robot arm with custom stepper drivers and Python control. | Affordable arm design — mechanical joints, driver electronics, and kinematics solver are well documented. |
| SO-ARM100 / 101 | [GitHub](https://github.com/TheRobotStudio/SO-ARM100) | LeRobot-compatible robot arm designed for AI training and teleoperation. | Direct integration with LeRobot ecosystem for Carokia's imitation-learning arm pipelines. |
| Niryo One | [GitHub](https://github.com/NiryoRobotics/niryo_one_ros) | 6-axis collaborative robot arm with ROS integration and 3D-printed construction. | ROS-native collab arm — reference for Carokia's safe, human-interactive manipulation. |
| Haddington Dexter | [Hackaday](https://hackaday.io/project/158779-dexter) | FPGA-controlled robot arm with high-precision positioning and novel kinematics. | FPGA-based control approach relevant to Carokia's low-latency, high-precision actuator control. |
| BiDexHand | [GitHub](https://github.com/wengmister/BiDexHand) | 16-DOF dexterous robotic hand with tendon-driven fingers. | Highly articulated hand design for Carokia's dexterous manipulation research. |
| RUKA Hand | [Website](https://ruka-hand.github.io/) | 15-DOF tendon-driven robotic hand buildable for ~$314. | Low-cost dexterous hand — proves that advanced manipulation hardware is accessible. |
| DexHand | [Website](http://www.dexhand.org/) | Open-source dexterous robotic hand project with community-driven development. | Community-built dexterous hand design patterns applicable to Carokia end-effectors. |

---

## 6. AI-Powered Robots

| Project | URL | What It Is | Carokia Relevance |
|---------|-----|------------|-------------------|
| LeRobot | [GitHub](https://github.com/huggingface/lerobot) | End-to-end robot learning framework from Hugging Face — imitation learning and RL for real robots. | Core AI training framework for Carokia's learned manipulation and locomotion policies. |
| NVIDIA JetBot | [GitHub](https://github.com/NVIDIA-AI-IOT/jetbot) | AI robot built on Jetson Nano with collision avoidance and object following. | Reference for deploying Carokia's neural networks on edge GPU hardware. |
| ROS-LLM | [GitHub](https://github.com/Auromix/ROS-LLM) | Framework for controlling ROS robots using large language models. | Direct reference for Carokia's LLM-driven task planning and natural-language control. |
| Donkey Car | [GitHub](https://github.com/autorope/donkeycar) | Self-driving RC car platform with end-to-end neural network driving. | Simple, proven end-to-end learning pipeline applicable to Carokia's autonomous navigation. |
| Mycroft AI | [GitHub](https://github.com/MycroftAI/mycroft-core) | Open-source voice assistant with skills framework and privacy-focused design. | Voice interaction architecture for Carokia's on-robot conversational interface. |
| Octo Model | [Website](https://octo-models.github.io/) | Generalist robot policy trained on Open X-Embodiment data for cross-embodiment transfer. | Pre-trained foundation model that Carokia can fine-tune for its specific robot morphologies. |

---

## 7. Security / Patrol

| Project | URL | What It Is | Carokia Relevance |
|---------|-----|------------|-------------------|
| SecurBot | [GitHub](https://github.com/introlab/securbot) | Autonomous security robot with patrol scheduling, anomaly detection, and ROS integration. | Architecture reference for Carokia's autonomous patrol and monitoring capabilities. |
| PatrolBot | [GitHub](https://github.com/bradleynull/patrolbot) | Raspberry Pi-based patrol robot with camera and motion detection. | Simple, low-cost patrol platform — useful for Carokia's embedded security deployments. |

---

## 8. Mobile Platforms

| Project | URL | What It Is | Carokia Relevance |
|---------|-----|------------|-------------------|
| TurtleBot3 | [GitHub](https://github.com/ROBOTIS-GIT/turtlebot3) | Standard ROS mobile robot platform with SLAM, navigation, and modular design. | De facto ROS learning platform — Carokia's baseline for mobile navigation development. |
| TurtleBot4 | [GitHub](https://github.com/turtlebot) | Latest-generation ROS 2 mobile robot with Create 3 base and advanced sensors. | Modern ROS 2 mobile platform reference for Carokia's wheeled navigation stack. |
| ROSbot 2.0 | [GitHub](https://github.com/husarion/rosbot-robomaker) | Autonomous mobile robot with SLAM, LIDAR, and cloud robotics integration. | Full-featured autonomous SLAM platform for benchmarking Carokia's navigation algorithms. |

---

## 9. Simulation

| Project | URL | What It Is | Carokia Relevance |
|---------|-----|------------|-------------------|
| Gazebo | [GitHub](https://github.com/gazebosim/gz-sim) | Multi-robot simulator with 100+ robot models, physics engines, and ROS 2 integration. | Primary simulation environment for testing Carokia robots in virtual worlds. |
| MuJoCo Playground | [GitHub](https://github.com/google-deepmind/mujoco_playground) | GPU-accelerated locomotion training environments built on MuJoCo. | Fast RL training for Carokia's locomotion policies with GPU-parallel rollouts. |
| Isaac Gym | [GitHub](https://github.com/isaac-sim/IsaacGymEnvs) | NVIDIA's GPU-accelerated RL training environments for robotics. | Massive parallelism for training Carokia's control policies — thousands of envs simultaneously. |
| Gymnasium-Robotics | [GitHub](https://github.com/Farama-Foundation/Gymnasium-Robotics) | Standard RL benchmark tasks for robotic manipulation and locomotion. | Standardized benchmarks for evaluating Carokia's RL algorithms against the community. |
| legged_gym | [GitHub](https://github.com/leggedrobotics/legged_gym) | Training framework for ANYmal and other legged robots using Isaac Gym. | Purpose-built legged locomotion training directly applicable to Carokia's quadruped policies. |

---

## 10. Swarm / Multi-Robot

| Project | URL | What It Is | Carokia Relevance |
|---------|-----|------------|-------------------|
| Robotarium | [GitHub](https://github.com/robotarium) | Multi-robot testbed with remote access for swarm algorithm research. | Infrastructure reference for Carokia's multi-robot coordination experiments. |
| TensorSwarm | [GitHub](https://github.com/TensorSwarm/TensorSwarm) | Reinforcement learning framework for controlling 100+ robots in swarms. | Scalable swarm RL directly applicable to Carokia's multi-agent coordination. |
| HeRo | [GitHub](https://github.com/verlab/hero_common) | 3D-printable swarm robots with ROS integration and low-cost BOM. | Affordable swarm hardware for Carokia's multi-robot testing and development. |

---

## 11. Robot Middleware & OS

| Project | URL | What It Is | Carokia Relevance |
|---------|-----|------------|-------------------|
| ROS 2 | [GitHub](https://github.com/ros2/ros2) | Industry-standard robotics middleware with pub/sub, lifecycle management, and vast ecosystem. | Core communications backbone for any multi-node Carokia system. |
| micro-ROS | [GitHub](https://github.com/micro-ROS) | ROS 2 on microcontrollers (ESP32, STM32) via lightweight client library and agent bridge. | Enables Carokia firmware on MCUs to participate directly in the ROS 2 graph. |
| Zenoh | [GitHub](https://github.com/eclipse-zenoh/zenoh) | Rust-native zero-overhead pub/sub middleware for robotics, IoT, and edge computing. | High-performance, low-latency data plane with native Rust support for Carokia. |
| dora-rs | [GitHub](https://github.com/dora-rs/dora) | Rust robotics dataflow framework — 10x faster than ROS 2 with zero-copy shared memory. | Modern Rust-native alternative to ROS for performance-critical Carokia components. |
| OpenRR | [GitHub](https://github.com/openrr/openrr) | Rust robotics platform with robot client abstractions and navigation interfaces. | Ready-made Rust abstractions for motor control and navigation in Carokia's Rust stack. |
| Foxglove | [GitHub](https://github.com/foxglove/studio) | Web-based robotics observability studio for debugging sensor streams and logged data. | Powerful observability layer for debugging Carokia sensor streams and experiments. |

---

## 12. AI/ML for Robotics

| Project | URL | What It Is | Carokia Relevance |
|---------|-----|------------|-------------------|
| OpenCV | [GitHub](https://github.com/opencv/opencv) | Comprehensive computer vision library with 2,500+ algorithms. | Foundation for all Carokia vision pipelines — from stereo depth to object detection. |
| ORB-SLAM3 | [GitHub](https://github.com/UZ-SLAMLab/ORB_SLAM3) | Visual-inertial SLAM supporting monocular, stereo, and RGB-D cameras. | State-of-the-art open-source SLAM for Carokia's navigation and localization. |
| Nav2 | [GitHub](https://github.com/ros-navigation/navigation2) | ROS 2 navigation framework with path planning, obstacle avoidance, and behavior trees. | Drop-in autonomous navigation stack for wheeled or legged Carokia platforms. |
| Open3D | [GitHub](https://github.com/isl-org/Open3D) | 3D data processing library for point clouds, meshes, and 3D ML pipelines. | 3D reconstruction and point-cloud-based grasping for Carokia's perception stack. |
| Candle | [GitHub](https://github.com/huggingface/candle) | Pure-Rust ML inference framework — minimalist, fast, and no Python dependency. | Rust-native ML inference for deploying models directly in Carokia's Rust pipeline. |

---

## 13. Rust Robotics Ecosystem

| Project | URL | What It Is | Carokia Relevance |
|---------|-----|------------|-------------------|
| dora-rs | [GitHub](https://github.com/dora-rs/dora) | Dataflow-oriented robotics architecture in Rust with hot-reloading and Python interop. | Primary Rust robotics framework candidate for Carokia's core architecture. |
| OpenRR | [GitHub](https://github.com/openrr/openrr) | Rust robotics platform with trajectory control and navigation interfaces. | Rust motor control and navigation abstractions for Carokia's actuator stack. |
| Zenoh | [GitHub](https://github.com/eclipse-zenoh/zenoh) | Communication middleware in Rust bridging ROS 2, MQTT, and DDS. | Native Rust middleware fitting into Carokia's Rust-first architecture. |
| ros2_rust | [GitHub](https://github.com/ros2-rust/ros2_rust) | ROS 2 client library for Rust — write ROS 2 nodes in safe Rust. | Bridges Carokia's Rust code into the broader ROS 2 ecosystem. |
| opencv-rust | [GitHub](https://github.com/twistedfall/opencv-rust) | Rust bindings for OpenCV — safe, idiomatic access to computer vision. | Computer vision in Rust for Carokia's perception pipeline without Python overhead. |
| whisper-rs | [GitHub](https://github.com/tazz4843/whisper-rs) | Rust bindings for whisper.cpp — on-device speech-to-text. | On-robot voice command recognition in Carokia's Rust voice pipeline. |
| Rig | [GitHub](https://github.com/0xPlaygrounds/rig) | Rust LLM agent framework supporting Ollama, Claude, and other providers. | Rust-native agent framework for Carokia's LLM-driven decision-making. |

---

## 14. Rust LLM Integration

| Project | URL | What It Is | Carokia Relevance |
|---------|-----|------------|-------------------|
| Rig | [GitHub](https://github.com/0xPlaygrounds/rig) | Agent framework for Rust supporting Ollama and Claude with tool-use patterns. | Primary framework for Carokia's Rust-based LLM agent architecture. |
| rust-genai | [GitHub](https://github.com/jeremychone/rust-genai) | Multi-provider LLM client in Rust — unified API across OpenAI, Anthropic, Ollama, etc. | Single abstraction for switching between LLM providers in Carokia's brain. |
| ollama-rs | [GitHub](https://github.com/pepperoni21/ollama-rs) | Rust client library for Ollama — run local LLMs with a typed API. | Local LLM inference client for Carokia's on-device reasoning. |
| anthropic-rs | [GitHub](https://github.com/AbdelStark/anthropic-rs) | Rust SDK for the Claude API with streaming and tool-use support. | Cloud LLM integration for Carokia's high-capability reasoning tasks. |

---

## 15. Hardware / Electronics

| Project | URL | What It Is | Carokia Relevance |
|---------|-----|------------|-------------------|
| VESC | [GitHub](https://github.com/vedderb/bldc) | Open-source brushless motor controller with FOC and CAN bus networking. | Proven BLDC driver for Carokia actuators with multi-axis CAN bus daisy-chaining. |
| ODrive | [GitHub](https://github.com/odriverobotics/ODriveHardware) | High-performance dual-axis brushless motor controller with trajectory planning. | Dual-motor servo drive for Carokia joint actuators requiring precise control. |
| SimpleFOC | [GitHub](https://github.com/simplefoc/Arduino-FOC) | Arduino-compatible FOC library for BLDC and stepper motors. | Low-barrier FOC motor control on Arduino and ESP32 for Carokia prototyping. |
| ESP32 | [GitHub](https://github.com/espressif/esp-idf) | Dual-core WiFi+BLE microcontroller with rich peripheral support. | Workhorse MCU for Carokia sensor nodes, motor controllers, and wireless peripherals. |

---

## 16. Datasets & Research

| Project | URL | What It Is | Carokia Relevance |
|---------|-----|------------|-------------------|
| Open X-Embodiment | [GitHub](https://github.com/google-deepmind/open_x_embodiment) | 1M+ robot trajectories across 22 embodiments for cross-robot transfer learning. | Massive pre-training dataset for Carokia's foundation manipulation and locomotion models. |
| Everything LLMs + Robotics | [GitHub](https://github.com/jrin771/Everything-LLMs-And-Robotics) | Curated collection of papers and resources on LLM-robot integration. | Research survey keeping Carokia up to date on LLM-robotics state of the art. |

---

## Contributing

Found a project that should be on this list? Contributions are welcome.

1. Fork this repository.
2. Add the project to the appropriate category table (or propose a new category).
3. Fill in all four columns: **Project**, **URL**, **What It Is**, and **Carokia Relevance**.
4. Open a pull request with a brief note on why the project is relevant.

---

## Mapping to Carokia

How these projects map to Carokia's core capabilities:

| Carokia Capability | Key Projects |
|--------------------|-------------|
| **Walking / Locomotion** | Stanford Pupper, Mini Pupper, Stanford Doggo, MIT Mini Cheetah, CHAMP, ODRI Solo, Upkie, DOGZILLA, legged_gym, MuJoCo Playground |
| **Flying** | ArduPilot, PX4, Crazyflie, GAAS, MiniHawk VTOL, Isaac Gym |
| **Swimming / Underwater** | BlueROV2, ArduSub, OpenROV |
| **Manipulation (Arms & Hands)** | PAROL6, SO-ARM100, Niryo One, BiDexHand, RUKA Hand, DexHand, LeRobot |
| **Thinking / AI Brain** | LeRobot, Octo Model, ROS-LLM, Rig, rust-genai, ollama-rs, anthropic-rs, Candle |
| **Seeing / Perception** | OpenCV, ORB-SLAM3, Open3D, opencv-rust, Nav2 |
| **Speaking / Voice** | Mycroft AI, whisper-rs, Piper TTS (see llama.cpp ecosystem) |
| **Swarming / Coordination** | Robotarium, TensorSwarm, HeRo, Crazyflie |
| **Patrolling / Security** | SecurBot, PatrolBot, TurtleBot3, TurtleBot4, ROSbot 2.0 |
| **Simulation / Training** | Gazebo, MuJoCo Playground, Isaac Gym, Gymnasium-Robotics, legged_gym |
| **Rust-First Architecture** | dora-rs, OpenRR, Zenoh, ros2_rust, opencv-rust, whisper-rs, Rig, Candle |
| **Motor Control / Actuation** | VESC, ODrive, SimpleFOC, ESP32 |

---

## License Notice

The projects listed in this catalog are independent open-source efforts, each governed by its own license (MIT, Apache-2.0, GPL, BSD, etc.). Inclusion in this list does not imply any licensing relationship with Carokia Robotics. Always check a project's license before incorporating its code.
