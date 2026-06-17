# VLA ROS2 Workspace
![ROS 2 Humble](https://img.shields.io/badge/ROS%202-Humble-blue)
![Ubuntu 22.04](https://img.shields.io/badge/Ubuntu-22.04-E95420)

ROS2 workspace for integrating and testing Vision-Language-Action (VLA) models.

This workspace uses **vcstool** to manage external repositories and automatically fetch all required ROS2 packages and dependencies.

## Prerequisites

Install the required tools:

```bash
sudo apt install python3-vcstool python3-rosdep
```

Initialize rosdep (required only once per machine):

```bash
sudo rosdep init
rosdep update
```

## Setup

### 1. Import all repositories

```bash
mkdir -p src

vcs import src < vla.repos
```

### 2. Initialize Git submodules

Some packages contain Git submodules that must be initialized after importing the repositories.

```bash
vcs custom src --git --args submodule update --init --recursive
```

### 3. Install ROS dependencies

```bash
rosdep install --from-paths src --ignore-src -r -y
```

### 4. Build the workspace

```bash
colcon build
```

### 5. Source the workspace

```bash
source install/setup.bash
```

## Updating the Workspace

Pull the latest changes from all repositories:

```bash
vcs pull src
```

Update submodules:

```bash
vcs custom src --git --args submodule update --init --recursive
```

## Repository Structure

```text
.
├── src/                # ROS2 packages managed by vcstool
├── vla.repos           # Repository manifest
├── offline_VLA_tests/  # Offline evaluation datasets/tests
└── husky_detection_test_1/
```

## Notes

- All ROS2 packages are managed through `vla.repos`.
- Some VLA integrations contain additional Git submodules.
- The workspace provides a common ROS2 framework for integrating and evaluating multiple VLA backends.