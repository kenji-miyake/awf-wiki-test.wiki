## Attendees

- Geoffrey Biggs (The Autoware Foundation)
- Esteve Fernandez (The Autoware Foundation)
- Simon Thomson (Tier IV)
- Sandro Merkli (Embotech)
- Josh Whitley (AutonomouStuff)
- Dejan Pangercic (Apex.AI)
- Christopher Ho (Apex.AI)
- Brian Shin (LGE)
- Brian Holt (Parkopedia)


**Minutes** Geoffrey Biggs

## Agenda

1. Follow up on [tasks from previous meetings](https://gitlab.com/autowarefoundation/autoware-foundation/issues?label_name%5B%5D=aswg_action_item)
1. AVP demo task management
   1. Review of progress
   1. Creation of additional tasks for [Milestone 1](https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/-/milestones/23).


## Topics

### Tasks follow-up

https://gitlab.com/autowarefoundation/autoware-foundation/issues?label_name%5B%5D=aswg_action_item

- #7
  - Brian and Dejan have spoken; the car properties currently available in the sim have been available for 2.5 months, and how to change them. If more is necessary then that needs to come from AS and be driven from development.
- #6, #8
  - Dejan to follow up
  - Currently looking at capturing Velodyne LiDAR and Xsense GPS/IMU; drivers for both of these are available
- #1, #2
  - Infrastructure set up on AWS and automatically spawning new runners. CI jobs are being picked up and running.
  - Currently testing for Autoware.AI.
  - Still to be done is setting up the CI at GitLab


### AVP demo task progress update

https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/-/milestones/23

- Simulator
  - Good progress is being made on resolving issues.
- Trajectory replay-based mock planner
  - MRs will be started in the next day or two
- Localisation nodes have been ported and are usable. Just need to be set up with our chosen input data.
- Vehicle interface (MS2) will be open-sourced by the end of next week. Just one small fix to do.
- NDT (MS2) will be done by the of the month; just some boiler plate stuff to be done.
- Where to store AVP launch files?
  - The launch files for AVP will include nodes from outside of Autoware. Where should we put these launch files?
  - Create a package in `src/tools/` and store the launch files in there.