# Participants
* Ryohsuke
* Geoff
* Hatem
* Kenji
* Liyou
* Angelo
* Brian
* Josias
* Punnu
* Michael

# Discussion Topics
* Meeting Time
  * We have been holding meetings at 13:00(UTC), but due to the end of summer time, there will be an hour difference for people in some countries (US, UK)
  * We want to discuss which time is best for everyone. 13:00(UTC) or 14:00(UTC)
  * We will be holding meeting at 14:00(UTC)

# Lanelet Sample Map
  * https://discourse.ros.org/t/autoware-maps-wg-10-10-2019-minutes/10968/6
  * Guildford and NCP London Bridge maps are added
  * bug fix for AutonomouStuff
    * lane connection bug is still present
  * Parkopedia started to load 3D representation to Simulator(Gazebo)
    * Next step: Carla or LG Simulator? -> Simulator WG to decide
    * Apex asking Lawyer about license issues around simulators for hackathon
  * Conversion to OpenDRIVE is work in progress
    * First OpenDRIVE map would be available in two weeks
    * One way conversion from Parkopedia internal format->OpenDRIVE v1.4H

# Planner Data Structure
  * [2019.11.07_Planning_Data_Structure_for_Autoware_Maps_WG.pdf](uploads/8b6b4492c7093c62593590e7217fe25c/2019.11.07_Planning_Data_Structure_for_Autoware_Maps_WG.pdf)
  * Lane Planner is already implemented in Lanelet2 library
  * Global Planner may need revisit when we need to support even larger area
    * e.g. only high way graph
  * If we are going for realtime, we want to limit size of maps
    * global planning should be done in server. (still needs discussion) 
    * https://nds-association.org/map-data-on-demand/

# Hackathon in April
  * https://discourse.ros.org/t/autoware-meeting-at-roscon-19/11263/12
  * We would need to have all waypoint following functionality before the Hackathon starts
  * Tasks that needs to be done
    * Prepare maps for the target area (Lanelet2 or OpenDRIVE)
    * Create map libraries for Autoware.Auto (Global Planner, Behavior Planner, etc)
      * Should we go with Lanelet2, customized Lanelet2, or create one from Scratch
      * Concerns:
        * Realtime(deterministic) process
        * Code quality
        * Aim of the library is research, not production
      * If API is similar to what we want, we can go with Lanelet2 first and reimplement backend
        * Feeding back to original repository might be difficult if change is large
        * Keep functions same so that impact on other modules would be minimal
      * **Parser for OpenDRIVE to Lanelet2 internal data structure**

# Map Functional Requirements
  * https://discourse.ros.org/t/autoware-map-wg-hd-map-functional-requirements/10788/4
  * organized functional requirements into a table
  * add new column "Supported by Lanelet2 Library"
  * if you notice anything missing, post comment on the thread

# Next Meeting
* Held on 2019/11/21