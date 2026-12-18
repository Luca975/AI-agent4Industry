# AI-Agent for Industry
An **AI-agent** for industrial robotic manipulation on Niryo Ned2 arm(s).

## Prerequisites
 
| Component | Version |
|-----------|---------|
| OS        | Ubuntu 24.04 LTS (Noble) |
| ROS 2     | Jazzy Jalisco |
| Python    | 3.12 (system default on 24.04) |
 
A working ROS 2 Jazzy installation is assumed. If not installed, follow the official guide: <https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html>

---
 
## 1. Install the Niryo ROS 2 driver
 
Install it following the official guide:
 
> **Official installation guide:** <https://github.com/NiryoRobotics/ned-ros2-driver#building-from-source>

The driver lives in its own colcon workspace (`~/ros2_drivers_ws`) with its own venv, kept separated from this repo.

---

## 2. PlanSys2 and the custom packages
 
### Install PlanSys2
 
Install the PlanSys2 binaries following the official guide.
 
> **Official installation guide:** <https://plansys2.github.io/getting_started/index.html#installation>

PlanSys2 runs the default plan solver of the specific version installed. This project was developed and tested with PlanSys2 2.0.18, whose default solver is POPF.

### Repository layout

The repo root is the colcon workspace:
```
autonomous_nyrio/                     # repo = colcon workspace
├── pddl/                              # PDDL domain + problem template
├── scenes/
│   └── scene.json                     # live scene description (edited outside packages)
├── agent/                             # LangGraph ReAct agent
│   ├── agent_state.py                 
│   ├── agent_context.py               
│   ├── agent_graph.py                 
│   ├── agent_nodes.py                 
│   ├── agent_tools.py                 
│   ├── agent_types.py
│   ├── agent_prompts.py                 
│   ├── plansys2_lib/                  # ROS 2 client nodes
│   └── main.py                        # agent entry point
├── test_script.py
├── bringup.launch.py                  # ROS2 stack launcher script
└── src/
    ├── niryo_env_interfaces/          
    ├── niryo_env_perception/          
    ├── niryo_world_interfaces/        
    ├── niryo_world_model/             
    ├── niryo_safety/                  
    └── niryo_plansys2_actions/        
```

### Build the custom packages
 
The custom packages depend on the Niryo driver interfaces, so the driver workspace must be sourced before building.
 
```bash
git clone https://github.com/dessertlab/autonomous_nyrio.git
cd autonomous_nyrio
 
# Build the C++ packages
source /opt/ros/jazzy/setup.bash
source ~/ros2_drivers_ws/install/setup.bash
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
 
# Source the workspace overlay
source install/setup.bash
``` 
---

## 3. LangGraph agent (Python virtual environment)
 
### Create the venv
 
```bash
cd autonomous_nyrio
source /opt/ros/jazzy/setup.bash
source install/setup.bash
 
# Create the venv with access to system (ROS 2) packages
python3 -m venv --system-site-packages agent-env
source agent-env/bin/activate
```
 
### Install dependencies
 
 
```bash
pip install -U --ignore-installed langgraph langchain-openai
```

### LLM backend

The agent queries an OpenAI-compatible chat endpoint, whose URL is read from `VLLM_BASE_URL`.
Any server exposing this API can be used, provided it supports tool calling (structured `tool_calls` in the response). This project was developed with vLLM.

### Verify the environment
 
```bash
python -c "import rclpy, langgraph; print('ok')"
```
---

## 4. Running the system

Make sure the LLM endpoint is running and reachable at `VLLM_BASE_URL`.
The system requires **two terminals**, run in this order from the host:
 
### Terminal 1 — ROS2 stack
 
```bash
cd ~/autonomous_nyrio
source /opt/ros/jazzy/setup.bash
source ~/ros2_drivers_ws/install/setup.bash
source install/setup.bash
ros2 launch bringup.launch.py
``` 

### Terminal 2 — LangGraph agent
 
```bash
cd ~/autonomous_nyrio
source /opt/ros/jazzy/setup.bash
source ~/ros2_drivers_ws/install/setup.bash
source install/setup.bash
source agent-env/bin/activate
python3 agent/main.py
```
 
---