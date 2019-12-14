## Attendees
 - Esteve Fernandez (The Autoware Foundation)
 - Brian Holt (Parkopedia)
 - Sandro Merkli (Embotech)
 - Ryohsuke Mitsudome (Tier IV)
 - Stefan Schuermans (Silexica)
 - Dejan Pangercic (Apex.AI)
 - Liyou Zhou (Arm)
 - Dmitry Zelenkovsky (LGE)
 - Josh Whitley (AutonomouStuff)
 - Sanjay Krishnan (Apex.AI)
 - Tobias Augspurger (Streetscooter)
 - Riko Brandes (Streetscooter)

**Minutes** Esteve Fernandez

## Agenda:
 - 100% Understand the interfaces and the algorithms behind the architecture that Chris proposed last week 
 - Architecture drawing 4)
 - Write down work packages (= Gitlab issues) that each party should do
 - Understand how to write ROS 2 nodes (example ROS 2 node 3)
 - Understand how to write ROS 2 launch files (example ROS 2 launch file)
 - Understand how to write unit and launch_testing tests (example launch test)
 - Make sure everyone is comfortable with ade and the forking/branching model (documentation on installation and development setup 1)

## Discussion
 - Additional agenda item (Brian Holt): Safety cases from the recent publications in https://avp-project.uk/ can be used as a reference for what we need.
 

## Autoware AVP Architecture ![Autoware.Auto_AVP_Architecture__AAAA_-Planning_Workshop_Dec_10](uploads/f671e488c8ef9061f3ae1de61bab5e43/Autoware.Auto_AVP_Architecture__AAAA_-Planning_Workshop_Dec_10.png)

# MS1:
 - MotionPlanner2 (Sandro)
 - Localization (from simulation, publish ground truth) (Dmitry)
 - mpc_controller (already exists, Esteve)
 - vehicle_interface (joystick driver https://github.com/ros2/joystick_drivers, it can talk with LGSVL, Apex.AI open sources it) (Esteve)
 - Simulation (acc is binary, we need some vehicle dynamic in the simulator) (Dmitry)
 - Simulator docker container (Dmitry)
 - Waypoint paths (Brian Holt)
 - Node to translate from ENU to GPS (Esteve)
 - Produce a transform between map origin and vehicle location in ENU coordination (Dmitry)
 - Port robot_pose_ekf from ROS 1 to ROS 2 for the vehicle_state_estimator (Josh)

# MS2: follow waypoints with the ndt_localizer
 - ndt_localizer (Esteve)
 - lidar_detector (Esteve)
 - Extend MotionPlanner2 to take bounding boxes from the lidar_detector (Sandro)
 - map_publisher (Brian Holt)

# MS3:  integration of MS2 on the actual vehicle and replace trajectory record/replayer with a motion planner 
 - ssc controller (Josh)
 - Car ready to go: pacmod updates from AS, sensors, ECU, etc. (Esteve)
 - Parking motion planner (Sandro)
 - Mock traffic management system via rviz2 plugin for pose clicking (Esteve)

# MS4:  test on the vehicle with the real motion planner and integrate HD map
- hd_map_producer (Brian Holt)
- Parking motion planner to take in contstraints from the HD map (Sandro)
- import HD map from parkopedia into LGSVL sim (Dmitry) => 
- https://avp-project.uk/downloads
- Embotech to give Parkopedia tips on how they expect "/lanes" message to look today (Sandro)
- https://avp-project.uk/path-planning-using-the-osm-xml-map => Embotech to try out this
- Demo designate three dropoff points then three summon points, one parking spot and hardcode them in the map.

# MS5: integration on the vehicle and physical parking lot
 - Simple state tracker to keep the track of the states - is the car in the drop-off point, parking spot, summon spot. (Brian Holt)
 - Behaviour Planner: start with the designated drop-off point, summon point and parking spot. (?)
 - Once that works expand on the number of parking spots (Ryosuke) 
 - Embotech would need a geometric information as an output 

# Action items not tied to a specific milestone:
 - Remove Atom from the Autoware documentation
 - Document how dependencies are managed with the help of the ROS buildfarm
 - Describe upstream first approach: develop code in Autoware.Auto and then spun it off as much as possible

# Pending issues
 - Flesh out LifeCycleNodes guidelines with examples
    - Figure out why Composable nodes and LifeCycle nodes can't be instantiated via ROS 2 Launch
 - Agree on the coordinate transform part
 - hd_map_publisher performance. Serialization is binary and neds to be converted back on the Behavior Planner side
 - Split map into HD map and PCD map
    - PCD map is published
    - HD map used as a library via Lanelet2. Extend Lanelet2 library with additional features
 - Integrate safety documents https://avp-project.uk/publication-of-safety-documents
 - Design error management on the node level