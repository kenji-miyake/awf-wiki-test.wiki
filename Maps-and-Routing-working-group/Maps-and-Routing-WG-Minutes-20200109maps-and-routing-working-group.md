# Attendees
* Ryohsuke
* Dejan
* Kenji
* Simon

# Action items from last meeting:
* (Simon) try using the map in LG Simulator + Autoware.AI 
* (Anyone) ask Embotech to give us tips about `/lane` topic for motion planner
* (Michael) create PROJ string Projector to Lanelet2 upstream
* (Ryohsuke) create Discourse thread to discuss how we handle PCD + HD Map + Origin 
* (Parkopedia) comment on https://discourse.ros.org/t/map-library-for-autoware-auto/11720/ 


# Discussion Topics
## AVP in April
* **LG Simulator map:** 
https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/issues/190.
Two maps are different. No entry and exits in Parkopedia's map and some turns are too sharp. One made from sensor data(LGE), one made by Parkopedia (from googlemap?). We need someone to go to the site and validate the map.  (Ryohsuke to email Brian cc. Dejan, Geoff).
We need to define regions we are using in AVP demo. Top loop is current option.

* **/lane topic message type:**
Tier IV would post comments about internally designed route message on https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/issues/165
Tier IV to create MR that receives lanelet map and create route message.

* **Create PROJ Projector PR to Lanelet2 upstream:**
https://github.com/fzi-forschungszentrum-informatik/Lanelet2/pull/74
Discussion going on whether to use PROJ library or geographiclib library.

*  **Georefencing Point Cloud Map:**
https://discourse.ros.org/t/georeferencing-pointcloud-map/12454
waiting for suggestion from other developers.
Dejan would comment on how Apex have been handling this.

## About Autoware.auto map library
* [Discourse Thread](https://discourse.ros.org/t/map-library-for-autoware-auto/11720/)
