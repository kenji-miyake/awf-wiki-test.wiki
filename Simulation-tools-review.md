## Architecture

![architecture_AWF_sim](uploads/935a405f4ab66d6ebcfddb780323e99e/architecture_AWF_sim.png)

## Scenario Runners

### General :

| Tool name | Supported scenario formats | Communication interfaces | GUI | Cloud deployment |
| ------ | ------ | ----- | ----- | ----- |
| TierIV scenario_simulator_v2 | TierIV format, OpenSCENARIO 1.0 | ----- | ----- | ----- |
| PolyVerif | SCENIC, Python | PythonAPI (SVL) | ----- | ----- |

### Detailed description of integration interface

- #### TierIV scenario_simulator_v2

...

- #### PolyVerif

...

## Simulators

### General :

| Tool name | Description |  Link | ROS2 Support | Multiple Ego-vehicles |
| ------ | ------ | ----- | ----- | ----- |
| TierIV Traffic Simulator | Simplified simulator for simulating a traffic flow in urban area.  Traffic simulator has a C++ API for controlling NPCs behaviour in the scenario that can be used by Scenario Runner to execute the scenario | https://tier4.github.io/scenario_simulator_v2/design/TrafficSimulator/ | X | - |
| SVL | SVL is one of the most mature simulators available. It provides integration with Apollo Auto and Autoware platforms, as well as communication interfaces for ROS and ROS2. Simulation is based on Unity Engine and supports real-time simulation of all the sensors required for autonomous driving research (using distributed simulation if needed). It is free to use with source code available on GitHub.   | https://svlsimulator.com/ | X | X |
| CARLA | Carla is one of the most popular simulators for autonomous driving research. It has flexible API for all aspects of simulations (traffic generation, pedestrians behaviour, sensors etc.). Carla provides simulation of multiple sensors, hardware in the loop integration and ROS interface. Big advantage of CARLA simulator is availability of high number of digital assets (urban layouts, vehicles, buildings) that can be used freely.  | https://carla.org/ | - | - |
| RoSi | RoSi is an entire simulation platform for E2E validation and testing of Autonomous vehicles. Its part is Unity based simulation with high performance ROS2 communication and optimized simulation of multiple ego-vehicles. Main focus of RoSi simulation platform is simulation of confined areas use cases | https://robotec.ai/ | X | X |

### Sensors : 

| Tool name | LIDAR (360) | LIDAR (Solid state) |  GNSS | Camera | RADAR | IMU | CAN | 
| ------ | ------ | ----- | ------ | ------ | ----- | ----- | ----- |
| TierIV Traffic Simulator | ------ | ----- | ------ | ------ | ----- | ----- |
| SVL | X | - | X | X | X | X | X |
| CARLA | X | - | X | X | X | X | X |
| RoSi | X | X | X | X | - | X | X |

## Scenario formats

| Format name | ------ | ----- |
| ------ | ------ | ----- |
| OpenScenario 1.0 | ------ | ----- |
| Tier IV Scenario | ------ | ----- |
| VSE | ------ | ----- |
| Python | ------ | ----- |
| OpenScenario 2.0 | ------ | ----- |
| Scenic | ------ | ----- |
| RSDL | ------ | ----- |

## Metrics

### Object detection

| Metric name | Cargo ODD requirements | Racing ODD requirements | ----- |
| ------ | ------ | ----- | ----- |
| Bounding box detection per frame | ------ | ----- | ----- |
| Detection success rate | ------ | ----- | ----- |
| Object detection ranges | ------ | ----- | ----- |
| Distance based object detection success rate | ------ | ----- | ----- |

### Control

| Metric name | Cargo ODD requirements | Racing ODD requirements | ----- |
| ------ | ------ | ----- | ----- |
| Time to collision | ------ | ----- | ----- |
| Response time available with object's original location(first frame of detection) | ------ | ----- | ----- |
| Response time available in AV stack with perception stack's performance(first frame of detection) | ------ | ----- | ----- |
| Delay in response due to perception stack in AV | ------ | ----- | ----- |

### Localization

| Metric name | Cargo ODD requirements | Racing ODD requirements | ----- |
| ------ | ------ | ----- | ----- |
| Deviation of ego vehicle's location from Ground Truth location | ------ | ----- | ----- |
| Max/Min/Mean Deviation per scenario | ------ | ----- | ----- |

### Mission Planning

| Metric name | Cargo ODD requirements | Racing ODD requirements | ----- |
| ------ | ------ | ----- | ----- |
| Reached at defined Goal post - T/F | ------ | ----- | ----- |
| Destination goal deviation | ------ | ----- | ----- |
| Number of collisions during scenario drive | ------ | ----- | ----- |
| Path travelled on drivable area or not - T/F | ------ | ----- | ----- |

