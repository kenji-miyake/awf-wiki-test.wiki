# Attendees
* Ryohsuke
* Brian
* Kenji
* Simon

# Discussion Topics
## Maps and Routing WG Meeting until April
* Take a vote on whether to do once in two week meeting or pend the meeting until April Demo is over
* Also needs approval from TSC

## AVP in April ##
https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/-/milestones

### MS1 ###
No issue related to this WG 

### MS2 ###

* Map Provider
  * https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/issues/183
  * https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/issues/205
  * We can go with Coordinates: ENU (see [here](https://discourse.ros.org/t/localization-architecture/8602/5) and [here](https://discourse.ros.org/t/georeferencing-pointcloud-map/12454/8))
  * Message type: https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/issues/136
  * Simon would see if he can do the improvements to current pointcloud map publisher. 

### MS3 ###

* Generate paths from driveable areas to chosen parking spaces
  * https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/issues/212
  * ask Parkopedia and Embotech about their consensus
### MS4 ###

* HD Map Validation  
  * https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/issues/190  
  * Requires colored pointcloud for validation
  * Set pick-up/drop-off zone
+ HD Map Producer  
    + https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/issues/188
    + needs projection defined
    + maybe use PROJ Projector (PR to Lanelet2 upstream) https://github.com/fzi-forschungszentrum-informatik/Lanelet2/pull/74
    + If we can't put PROJ projector into the upstream, then we might want to implement GeographicLib version of ENU projector
* Define Planning Messages
    * https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/issues/191
    * https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/issues/165
    * https://drive.google.com/open?id=1OFHzo29OBscus3PeRImSOraB2RPuRKo_UrL4P553tnk
    * https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/issues/165
    * TierIV posted comments about the messages
+ Path Planning using HD Map
    + https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/issues/192

## About Autoware.auto map library
* [Discourse Thread](https://discourse.ros.org/t/map-library-for-autoware-auto/11720/)
