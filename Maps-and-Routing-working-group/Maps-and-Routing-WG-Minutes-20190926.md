# Attendees
- Brian
- Ryohsuke
- Angelo
- Kenji
- Geoff
- Hatem
- Ian

# About Autoware Map WG
- Updated Autowarefoundation wiki: added goals and links to past discourse threads for past meeting minutes
- Meeting minutes will be kept as wiki page from this meeting. 
- We should utilize Discourse thread discussion instead of relying too much on zoom meeting
- Will be creating pages to organize Use Cases and Requirements in this Map Working Group Wiki as well 

# Autoware Hackathon
- Porting some nodes from autoware.ai stack to Autoware.auto
  - We have updated the stack to 18.04, set up ros1bridge, and started working on some nodes.
  - Individuals started to work on individual nodes


# Open Map Sample
- Angelo made some car park maps (lanelet2 maps)
  - Autonomous Stuff Park: some parking spaces are intersecting each other
  - NCP and GUILDFORD are multi floor car park.
  - Is OpenDRIVE map also created? -> Yes. OpenDRIVE is work in progress.
    - We will be creating converter for maps.
    - Some Lanelet2 tags clashes with default osm tags.
  - Maps will be available in next few days
    - How should we make it public?
  - We can use osm map for Carla using RoadRunner(Hatem will share information about it)

# Requirements for Detection
- Traffic Light might be related to valet parking as barriers can probably be treated similarly to traffic lights
- Barrier might be more difficult than traffic light since it requires interaction with vehicle/driver.
- We may be able to model both as basic Signal Object
  - with additional constraints
- Hatem will ask OpenDRIVE if we can have other signal objects in the map(like barriers and their states)
- Traffic Signs and other road objects are missing
  - There could be dynamic speed limits

# Until Next Meeting 20191009
- Continue discussing about discussion about following topics in following threads:
  - https://discourse.ros.org/t/autoware-map-wg-hd-map-functional-requirements/10788
  - https://discourse.ros.org/t/autoware-coordinate-systems/10662/4
- Try using Parkopedia's maps