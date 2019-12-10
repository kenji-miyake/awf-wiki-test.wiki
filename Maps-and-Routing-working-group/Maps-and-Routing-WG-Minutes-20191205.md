# Topics
## New Meeting Time
* We will be rotating meeting times. See [this page](https://discourse.ros.org/t/autoware-working-group-events-management/11655). 

## updates on Lanelet2 Map
* Maps seems to have correct lat/lon values now
* Next Action: Try loading updated lanelet map to LG Simulator and get feedback

## Map Converters
* LG Simulator or ASSURE Map could be used to convert maps between OpenDRIVE format and lanelet2
* Lanelet2 map exported from ASSURE Map has error due to GPS origin
* We may need to implement various projector modules to support different maps

## Map Library for Autoware.Auto
* [Discussion in discourse](https://discourse.ros.org/t/map-library-for-autoware-auto/11720) about what map library we should use.
* There are no requirements from Autoware.Auto about dependency to 3rd party libraries
* Our goal is to have library that we are "comfortable" to use
* Many developers have spent time learning Lanelet2 already, and they could be disencouraged to learn new Map library again
* Hatem has experience in having original API
  * Pros: supporting different format can be done by only adding new parser
  * Cons: Loader could be inefficient than dedicated library
* Any one else outside AWF using Lanelet2?
  * Seems to have new dataset available in lanelet2 for Academic use

## Hackathon in April
* List up tasks for Hackathon
  * Physical map file: Lanelet2 map already available
  * Test the map in simulator
  * Implement library, loader, and routing module
