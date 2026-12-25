# Week 1: Setting up my robotics workstation

**Dates:** 21–27 December 2026
**Goal:** Turn my laptop into a robotics development machine for the year ahead.

## Set up

- **Dual boot:** Ubuntu 26.04 LTS alongside Windows 11 on an Acer Nitro V14 (Ryzen AI 7, RTX 5060)
- **NVIDIA driver:** `nvidia-driver-620-open`, with Secure Boot key (MOK) enrolment
- **ROS 2 Lyrical** (desktop install) and **Gazebo** via `ros-lyrical-ros-gz`

## Decisions

- **Dual boot instead of WSL or Ubuntu only.** Native Linux works best for Gazebo and real robot hardware, while Windows stays for uni software and as a fallback for the GPU.
- **Ubuntu 26.04 + ROS 2 Lyrical instead of 24.04 + Jazzy.** RTX 50-series GPUs have known freeze issues on 24.04. The newer kernel and drivers in 26.04 give better support, Nav2 and MoveIt 2 are already released for Lyrical, and it is supported until 2031.

## Problems

1. **BitLocker.** My C: drive was encrypted, which blocks the Ubuntu installer. I saved my recovery key and turned BitLocker off before installing.
2. **Dead USB stick.** Windows showed it as "Removable, No Media". I diagnosed it step by step (driver reinstall, other ports, another computer) and confirmed the memory chip had failed. I tried a repair tool, but VirusTotal flagged the download as a trojan, so I deleted it without opening it. I borrowed a stick from a coursemate that already had Ubuntu 26.04.

## Results

- [ ] `ros2 run demo_nodes_cpp talker` + `ros2 run demo_nodes_py listener`

![ROS2 talker](week-01/screenshots/talker.png)
![ROS2 listener](week-01/screenshots/listener.png)

- [ ] turtlesim driven with the keyboard 

![Drawing with turtlesim](week-01/screenshots/turtlesim.png)

- [ ] Gazebo `shapes.sdf` demo running 

![Running shapes.sdf to test gazebo](week-01/screenshots/shapes.png)


## What I learned

- How disks are partitioned (EFI, recovery and data partitions) and what dual booting changes
- What Secure Boot and MOK keys are for
- How to install software from a new apt repository on Ubuntu
- The basics of Git configuration and SSH keys
- Always check downloads with VirusTotal before running them

## Next week

- PID control primer and the Johnson & Johnson *Robotics and Controls* job simulation on Forage
- Start the official ROS 2 tutorials (CLI tools, nodes and topics)
