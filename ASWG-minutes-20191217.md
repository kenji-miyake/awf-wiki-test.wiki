## Attendees

- Geoffrey Biggs (The Autoware Foundation)
- Esteve Fernandez (The Autoware Foundation)
- Dejan Pangercic (Apex.AI)
- Angelo Mastroberardi (Parkopedia)
- Filipe Rinaldi (Arm)
- Simon (Tier IV)
- Eiji Sekiya (Tier IV)
- Joe Speed (ADLink)
- Akihiko Tsukuda (eSOL)
- Josh Whitley (AutonomouStuff)
- Liyou Zhou (Arm)

**Minutes** Geoffrey Biggs

## Agenda

1. Follow up on [tasks from previous meetings](https://gitlab.com/autowarefoundation/autoware-foundation/issues?label_name%5B%5D=aswg_action_item)
1. AVP demo task management
   1. Setting of deadline dates for [milestones](https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/-/milestones?utf8=%E2%9C%93&search_title=AVP&state=&sort=)
   1. Task allocations
   1. Detailing of tasks for [Milestone 1](https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/-/milestones/23).
1. Description of the proposed architecture for the AVP demo
1. Discussion of and decision on coordinate transform(s) used


## Action items

https://gitlab.com/autowarefoundation/autoware-foundation/issues?label_name%5B%5D=aswg_action_item


## Topics

### Tasks follow-up

https://gitlab.com/autowarefoundation/autoware-foundation/issues?label_name%5B%5D=aswg_action_item

- Native Arm CI runners for Autoware.AI
  - Josh is waiting on access to the AWS credits.
  - @esteve to follow up and get @JWhitleyAStuff access to the credits.
- Autoware.Auto and LGSVL integration
  - Brian Shin has written and made available instructions for using the LGSVL simulator with Autoware.Auto
  - https://www.lgsvlsimulator.com/docs/autoware-auto-instructions/
- ROS 2 sensor driver status confirmation
  - A list of the sensors on the vehicle has been obtained. It uses two Velodyne VLP16's and an Xsense GNSS/IMU.
  - Drivers are available for both the Velodynes and the Xsense.
  - No other sensors will be used for the AVP demo.
- Capturing data from the carpark
  - @esteve to follow up with @dejanpan about what data is needed
- Getting physical properties of the car
  - LGE requires the car to be physically measured. AS does not have the equipment to do this.
  - LGE might have access to the necessary equipment -> task assigned to LGE.

### [Milestone](https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/-/milestones?utf8=%E2%9C%93&search_title=AVP&state=&sort=) deadlines

- Milestone due dates set to:
  - MS1: 2020/01/24
  - MS2: 2020/02/14
  - MS3: 2020/02/28
  - MS4: 2020/03/20
  - MS5: 2020/04/23

### Task allocations

- Task allocations were reviewed.

### Detailing of tasks for [Milestone 1](https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/-/milestones/23)

- Tasks for the first milestone were reviewed and more detail added where possible. Some new tasks were added and some tasks were broken down. [See the milestone for the relevant tasks](https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/-/milestones/23).
- The tasks are at a level where work can begin, but more detail is still necessary in places and more fine-grained tasks will need to be created as the work progresses.


### Description of the proposed architecture for the AVP demo

- [Architecture diagram is available here](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/ASWG-AVP-planning-minutes-20191210#autoware-avp-architecture)
- The initial architecture shortcuts global planning and localisation, replacing both with mocks, in the interests of getting development up and running. These will be replaced with real functionality in later milestones.
- Diagrams of the architecture as it will be at the end of each milestone are needed to we know what the interim targets are.
- Because of resource constraints, the architecture focuses only on the AVP use case. This means that it does not provide for more advanced autonomous driving features such as predicting future paths of dynamic obstacles.
- The architecture is intended to exist on a single computing node. Working with the Autonomy Hardware WG to get the AVP demonstration working on the boards they are producing will add too much complexity for our resource level, and is therefore pushed to after the AVP demo is complete in April, 2020.
- GPU information is integrated directly in the location estimate in the vehicle state estimator.


### Discussion of and decision on coordinate transform(s) used

- ENU (right-handed) with latlong is the most likely to be adopted because it is accepted by industry and Parkopedia has experience with this.
- OSM uses latlong, while OpenDrive uses a local coordinate frame with the reference given in a header.
- Deferred a decision on this until MS2 when more information is available.

### Using Eclipse Cyclone DDS in Autoware.Auto

- https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/issues/211
- ADLink is joining the Autoware Foundation, and will be contributing engineering resources to getting Autoware.Auto working with Eclipse Cyclone DDS.
- Eclipse Cyclone DDS is currently supported in ROS 2 Dashing and Eloquent, and is planned to be a tier 1 RMW in Foxy.