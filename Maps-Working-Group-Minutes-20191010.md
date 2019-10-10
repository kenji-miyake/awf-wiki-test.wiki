# Attendees
- Brian
- Ryohsuke
- Kenji
- Liyou
- Punnu
- Angelo
- Simon

# Zoom Meeting Link
- We will be continue using the same link for following meetings unless Brian is available.
  - We will create a thread to announce the working group meeting, and keep adding announcements to the same thread instead of creating new thread for each meeting
  - Otherwise Ryohsuke will create a new zoom link and announce it on Discourse
  - Brian will be not available for the meeting on Oct. 24, so Ryohsuke will host
- Hopefully we can have autowarefoundation domain accounts so that the meeting can be hosted by both Leader/Co-Leaders

# Lanelet Sample Map
- Parkopedia is still working on it
  - car park is flipped
  - should we release it with known bug and get feedback or should we fix them beforehand?
    - it is just flipped and is valid as a format. Then we can release it and still get valuable feedbacks
    - **map will be available today**
  - would like to release Carla landscape with the map at the same time
  - Are there height(Z) information? -> yes. They are defined by `ele` tags
  - Are there any original tags? -> Yes, and they can be accessed as Attribute Map using Lanelet2 API. Most of the taggings should be following Lanelet2 conventions

# MR in Autoware
- MRs for Lanelet2
  - There are still 11 MRs that needs to be merged
  - among 11, 8 are just for GUI settings, so main MR are 3 three left
  - anyone who is interested, feel free to review the code
  - No MR for OpenPlanner
    - Hatem may have been busy and wasn't able to make it in time 
- MRs for Map Coordinates
  - The MR adds (lat/lon) = (0,0) origin to convert GNSS message into xyz coordinate for Simulators
  - We probably should support general origin, and follow REP105 https://www.ros.org/reps/rep-0105.html
- There are no Autoware.auto MRs related to Maps
  - There still needs a lot more features before merging Map features. 

# Other Comments
- Please add comments to https://discourse.ros.org/t/autoware-map-wg-hd-map-functional-requirements/10788/2 for more detailed requirements. 

# Next Meeting
- Held on Oct. 24 as planned
  - Brian will not be there. Ryohsuke will host the meeting.
- Topics: 
  - Review the lanelet2 sample
  - Discuss detailed requirements from mission planning