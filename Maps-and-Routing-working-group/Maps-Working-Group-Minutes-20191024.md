# Attendees
- Ryohsuke
- Geoff
- Liyou
- Micheal
- Max
- Angelo
- Punnu

# New member
- Max from LGSVL working for importing/exporting maps in simulator

# MR in autoware.ai
- Most of MRs are already merged.
- 5 more to go. They should be done by November 1.

# Lanelet2 Sample Map
- Brian has uploaded the sample map
- Angelo has been fixing the map. New one should be available soon(A day or two). 
  - Curves are more smooth at intersections
  - Parking spaces are aligned. 
- Issues
  - Lanelets are not connected
  - Parking tagging is different from sample map by Lanelet2 main repository
  - Connection between lanelets and parking areas
    - Lanelets have nearest_space tag and parking areas have nearest_lane tag
    - We might want entry point for parking area
    - rather than sharing linestring between lanelet and parking area to indicate connection, tags are used to make sure that map represents geometry in real environment
    - How is this handled in OpenDRIVE? -> still needs to look into it
  - Max tried loading the map but failed. Probably due to same left bound and right bound.
  - how is this map created? -> It is modeled in CAD and converted into xml then to osm.

# High level planning
- Have been working on abstracting lanes into generic junction and edges for global planning
- Would like to list up functional requirements for global planning

# Other Comments

# Next Meeting
- 2019/11/7