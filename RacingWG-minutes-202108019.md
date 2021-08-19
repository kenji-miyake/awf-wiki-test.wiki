## Attendees

* John Christian (TierIV)
* Johannes Betz (University of Pennsylvania)
* Josh Whitley (Autoware Foundation)
* Steve Lemke (SVL Simulator)
* Larry Dimitrievski (TierIV)
* David Walmroth


**Minutes** John Christian / Johannes Betz

## Action items


## Topics

### Hackathon Status

* Hackathon report out and Autoware.Auto next steps (Josh)
    * Custom docker and instructions on Gitlab
    * Need to get official AWF Autoware.Auto build to create the image
    * Need to create task list to complete VESC/Vehicle Interface
        * Transport drivers need to be updated to be compatible with merge request to upstream Autoware.Auto
        * Add VESC driver to the upstream Autoware.Auto
        * Merge request already for integration of VESC Interface into Autoware.Auto, and this needs a lot of work (documentation clean up, functionality, etc. -- Josh will add comments for required changes)
        * Need to merge f1tenth_base_description folder
        * Need to address issue with Lidar in order to run on CL (mounted to high and doesn’t detect barriers accurately)
        * Need to develop working localization algorithm (NDT matching probably not fast enough, need alternative based on camera or lidar)
        * All the changes are in f1tenth_dev_jetson_test branch
        * Build_jetson.ch on an arm64 machine (required) to create docker
        * adrec_jetson file to load with f1tenth devices (e.g. lidar, joystick control)
* How to move forward with a committed Plan/Milestones (Open Discussion)
    * ROSCon F1TENTH Demo in Autoware Alley (Larry/CJ follow-up with Jack)
    * UCSD Winter Semester Program Launch