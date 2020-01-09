# Attendees
* Ryohsuke
* Brian
* Angelo
* Geoff
* Hatem
* Kenji
* Michael
* Simon

# Discussion Topics
### Update Lanelet2 Sample Map
* create drop-off or pick-up zone
* try loading latest map in Autoware
* try loading latest map in LG Simulator
  * Simon trying to work Lanelet2 with Simulator
  * LG has the 3D model, waiting for them to share
  * create issue to report the result in Autoware.AI repository
* Is there PCD map? -> https://discourse.ros.org/t/parking-lot-map/9052/12 

### AVP in April
* [Architecture](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/ASWG-AVP-planning-minutes-20191210#autoware-avp-architecture)
* Relevant Modules:
  * map_publisher (i.e pcd map loader)
    * map coordinates: ENU?
      * pcd and hd_map must align. Michael has tried using proj library to do this.
        ```# Target frame specified as a PROJ string for vector map projection target_frame: '+proj=tmerc +lat_0=38.95197911150576 +lon_0=-77.14835128349988 +k=1 +x_0=0 +y_0=0 +units=m +vunits=m' ```
      * PCD must be georeferenced
        * use separate file with origin or use custom PCD with new origin header
        * Autoware.AI uses PCD + HD Map + launch file
        * create Discourse thread to talk about the details
  * hd_map_producer
    * porting loader from Autoware.ai?
    * publish as topic or service
      * For the demo publishing as topic should be enough
      * Projector has to change from MGRS to ENU. Create PR for PROJ string projector to upstream -> Michael will look into it
  * behavior planner (i.e. path planner)
    * Waiting for Embotech to reply about /lane topic. If anyone can talk with them, please ask them to write in the related issue. https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/issues/191
    * Parkopedia is creating(internally) a node that does Loading OSM + Planning Shortest Path to target position + create waypoints.
    * Do we need to think about lane change? -> Not for the demo

### About Autoware.auto map library
* [Discourse Thread](https://discourse.ros.org/t/map-library-for-autoware-auto/11720/

# Action Items:
* (Simon) try using the map in LG Simulator + Autoware.AI
* (Michael) create PROJ string Projector to Lanelet2 upstream
* (Ryohsuke) create Discourse thread to discuss how we handle PCD + HD Map + Origin
* (Parkopedia) comment on https://discourse.ros.org/t/map-library-for-autoware-auto/11720/
* (Anyone) ask Embotech to give us tips about `/lane` topic for motion planner
