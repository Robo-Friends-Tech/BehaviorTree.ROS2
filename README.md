# BehaviorTree.ROS2
[![Test](https://github.com/BehaviorTree/BehaviorTree.ROS2/actions/workflows/test.yml/badge.svg)](https://github.com/BehaviorTree/BehaviorTree.ROS2/actions/workflows/test.yml)

This repository contains useful wrappers to use ROS2 and BehaviorTree.CPP together.

In particular, it provides a standard way to implement:

- Behavior Tree Executor with ROS Action interface.
- Action clients.
- Service Clients.
- Topic Subscribers.
- Topic Publishers.

Our main goals are:

- to minimize the amount of boilerplate.
- to make asynchronous Actions non-blocking.

# Documentation

- [ROS Behavior Wrappers](behaviortree_ros2/ros_behavior_wrappers.md)
- [TreeExecutionServer](behaviortree_ros2/tree_execution_server.md)
- [Sample Behaviors](btcpp_ros2_samples/README.md)

Note that this library is compatible **only** with:

- **BT.CPP** 4.6 or newer.
- **ROS2** Humble or newer.

## Branch `jazzy` (Robo-Friends-Tech fork)

This branch is the upstream `humble` branch, built and tested on **ROS 2 Jazzy**
(Ubuntu 24.04, `ros-jazzy-behaviortree-cpp` 4.11). The upstream code already
supports Jazzy (`RCLCPP_VERSION_GTE(28, 0, 0)` in `bt_service_node.hpp`).
Changes against `humble`:

- CI runs on Jazzy / Ubuntu Noble.
- Unused parameters in public headers are marked `[[maybe_unused]]`, so packages
  that include them build without warnings under `-Wall -Wextra`.
- ROS documentation links point to Jazzy.

Not released in the Jazzy apt repository: build it from source in the workspace.

Additionally, check **plugins.hpp** to see how to learn how to
wrap your Nodes into plugins that can be loaded at run-time.


## Acknowledgements

A lot of code is either inspired or copied from [Nav2](https://docs.nav2.org/).

For this reason, we retain the same license and copyright.
