# TE3002B_pzbIBVS


## Team: Funcionaba Ayer (Si Jalo)
| Name | Student ID | Role |
|---|---|---|
| David Alejandro Soni Cuevas | A01571777 | Optimal Predictive Controller and Numerical Optimization |
| David Gilberto Lomelí Leal | A01571193 | Hardware Integration, Actuation, and Nonlinear Filters |
| Irving David Ornelas García | A00839065 | Kinematic Modeling and State-Space |
| Abraham de Jesús Maldonado Mata | A00838581 | Perception Engineer and Classical Computer Vision |
| Carla Elizabeth Regalado Luna | A00837070 | DevOps, QA, and Experimental Data Analyst |

Image-Based Visual-Servoing (IBVS) Model Predictive Control (MPC) implementation for Puzzlebot.

**Overview**

This repository implements a model-predictive-control based image-based visual servoing pipeline for the Puzzlebot platform. It provides ROS 2 launch files, example scripts, parameter configuration, and visualization/detection tools to run and validate the IBVS controller in simulation or on a robot.

**Repository usage**

Note: this project is used as a git submodule inside a larger workspace rather than as a standalone repository. If you include it as a submodule, ensure your parent workspace's package names, launch references, and paths are adjusted accordingly. If you use this repository standalone, verify `package.xml`, `setup.py`, and launch file package names to match your environment. 

**Main repository reference**

The primary repository for this project is available at https://github.com/SoniDavid/TE3002B_mcrChallenge. This main repository is kept private and may require access permissions; this submodule/extract is provided for use within a larger workspace and may differ slightly from the private main repo (package names, launch paths, or additional resources).

**Features**

- MPC-based IBVS controller implemented in Python
- ArUco marker generation and visual detection utilities
- Launch files for detection-only, MPC with PC, and robot integration
- Simulation and validation scripts for interaction matrix and dead-zone analysis

**Requirements**

- ROS 2 Humble (ROS 2 launch files are Python-based)
- Python 3.8+
- Common Python packages: numpy, opencv-python, pyyaml (see `setup.py` for full list)
- Install ROS packages and system deps required by your ROS 2 distribution

**Installation**

1. Source your ROS 2 environment, e.g.:

	`source /opt/ros/<distro>/setup.bash`

2. From the repository root, install the Python package in editable mode:

	`python3 -m pip install -e .`

3. Ensure any system/ROS dependencies are installed for your distro (use `rosdep` where appropriate).

**Quick Start**

- Replace `<package>` below with this package name if different when using `ros2 launch`.
- Detection-only (visual detector): `ros2 launch <package> detect_only.launch.py`
- Run the MPC controller locally (PC): `ros2 launch <package> mpc_ibvs_pc.launch.py`
- Run with a robot interface: `ros2 launch <package> mpc_ibvs_robot.launch.py`
- Full MPC setup: `ros2 launch <package> mpc_ibvs.launch.py`

**Available Launch Files**

- [launch/detect_only.launch.py](launch/detect_only.launch.py)
- [launch/mpc_ibvs_pc.launch.py](launch/mpc_ibvs_pc.launch.py)
- [launch/mpc_ibvs_robot.launch.py](launch/mpc_ibvs_robot.launch.py)
- [launch/mpc_ibvs.launch.py](launch/mpc_ibvs.launch.py)

**Important Scripts**

- [scripts/generate_aruco.py](scripts/generate_aruco.py) — create ArUco marker images
- [scripts/mpc_ibvs_node.py](scripts/mpc_ibvs_node.py) — MPC IBVS ROS node
- [scripts/simulate_mpc_closed_loop.py](scripts/simulate_mpc_closed_loop.py) — run closed-loop simulation
- [scripts/visual_detector_node.py](scripts/visual_detector_node.py) — visual detection node
- [scripts/validate_interaction_matrix.py](scripts/validate_interaction_matrix.py) — interaction matrix validation
- [scripts/validate_dead_zone.py](scripts/validate_dead_zone.py) — dead-zone validation

**Configuration**

- Main parameter file: [config/mpc_ibvs_params.yaml](config/mpc_ibvs_params.yaml)

**Development & Validation**

- Use `simulate_mpc_closed_loop.py` for offline testing of controller behavior.
- Use the validation scripts to verify interaction matrix assumptions and dead-zone settings before running on hardware.

**Contributing**

Please open issues or pull requests for bugs, improvements, or questions. Include details about your ROS 2 distro and environment.

**License & Authors**

See `package.xml` and `setup.py` for metadata and license information.

