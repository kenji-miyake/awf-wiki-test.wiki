# Attendees

- Geoffrey Biggs (Tier IV)
- Ryohsuke Mitsudome (Tier IV)
- Servando German (Linaro)
- Akihiko Tsukuda (eSOL)
- Esteve Fernandez (Apex.AI)

**Minutes** Geoffrey Biggs

# Working group wiki page

- A wiki page for the working group has been created
  - https://gitlab.com/autowarefoundation/autoware-specification/wikis/autoware-working-group
- This page will provide information about the working group's status, activities, and meetings.

# Regular meeting time

- We need to meet regularly to keep up the pace of work
- Initially we will meet every two weeks
- Time slot: Wednesday every two weeks at 15:00 UTC
- Next meeting time:
  ```
  San Francisco, USA    Wed, 4 Sep 2019 at 08:00 PDT     
  Chicago, USA          Wed, 4 Sep 2019 at 10:00 CDT     
  Washington DC, USA    Wed, 4 Sep 2019 at 11:00 EDT     
  Barcelona, Spain      Wed, 4 Sep 2019 at 17:00 CEST    
  Berlin, Germany       Wed, 4 Sep 2019 at 17:00 CEST    
  Tokyo, Japan          Thu, 5 Sep 2019 at 00:00 JST     
  Corresponding UTC     Wed, 4 Sep 2019 at 15:00
  ```

# Interaction with the reference platform working group

- https://gitlab.com/autowarefoundation/autoware-specification/wikis/reference-platform-working-group
- We will need to work closely together because they will be providing the hardware for our software.

# Integration of Autoware.Auto and Autoware.AI

- https://gitlab.com/AutowareAuto/AutowareAuto/issues/122
- The current proposal is to have a repository that contains packages providing the necessary functionality for connecting Autoware.Auto and Autoware.AI together.
  - Launch files to use functions from Autoware.AI (via the `ros1_bridge`) to fill in the gaps in Autoware.Auto.
  - Custom bridges when data type conversions are necessary.
- The packages will depend on `ros1_bridge` and ROS 1 and ROS 2.
- The repository will be included in the Autoware.Auto `.repos` file by default, so when you install Autoware, if ROS 1 is available then it will compile the necessary bridges to provide integration, otherwise nothing will be done.
- Our first functionality to remove from Autoware.AI will be the drivers, which are being pushed up into the `ros_drivers` project.
- A major step in the short-term future will be moving NDT to Autoware.Auto.
- @sgermanserrano has had some success in using the bridge to connect .Auto and .AI as well, and will contribute to this work.

# Review and update tasks for the first Autoware milestone

- https://gitlab.com/groups/autowarefoundation/-/milestones/1
- Not enough people to do this work, so will do offline.

# Data recording and storage system

- https://gitlab.com/autowarefoundation/autoware.auto/autoware/issues/10
- eSOL wants to discuss with Tier 1 and OEM vendors to find out their requirements for data logging.
- eSOL will start a discussion on Discourse about what to store and when to store it.
- The ROSCon talk "Black Block Recorder: Immutable Black Box Logging via rosbag2 and DLTs" is relevant because immutable logs will be required by many industries and anywhere that liability is an issue, such as insurance.