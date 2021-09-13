## Attendees

* John Christian (TierIV)
* Johannes Betz (University of Pennsylvania)
* Steve Lemke (SVL Simulator)
* Larry Dimitrievski (TierIV)
* Josh Whitley (Autoware Foundation)


**Minutes** John Christian / Johannes Betz

### Action Points

* Autoware.Auto merge update (Josh)
https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/-/issues/1301
    * Need to complete the items under “Definition of Done” before any further development
      * Additional packages to be added to list by Josh…
      * f1tenth base description (offsets for single layer lidar)
      * Launch files (vesc interface/driver)
    * Remove the high level issues that were previously created and create new set of issues against known issues with the stack (e.g. localization on the CL track)
    * Need to bring this into the ASWG for discussion about options to address localization across the different track environments (CJ align with Mitsudome-san)
Describe chassis and sensor configuration
Track environments that we are targeting (CL, EVGrandPrix)
* evGrandprix Series
    * Sep 13-17 event in Lafayette
    * Propose ROS2/Autoware training session at the event (Larry)
      * Josh will confirm availability that week
    * Need to review Racing ODD definition to ensure coverage
* IAC Update
    * Teams are no longer using onboard CAN channels on the ADLink ECU
    * All changes by Clemson and IAC Base SW WG will not get merged back  into Autoware
    * Clemson: code quality issues, but should consider how to leverage/implement some of the functionality they developed in Autoware
      * Race control interface
      * Multi-gear shift control
    * IAC Base SW WG: used Auburn code that overlaps functionality in TierIV new architecture proposal
    * IAC Tickets (CJ to reach out to Jack to get tickets for everyone interested)
      * Josh, Steve and David need tickets
      * CJ, Larry, Johannes have
      * Plan is for Friday night Autoware group event/dinner
      * Race is Saturday 1-5pm

* Autoware.Auto merge questions:
Regarding the first point, is this related to the work Esteve from T4 has been doing on the transport drivers earlier this year? And are those changes already reflected on the f1tenth fork? Do we anticipate any issues that might arise in the Cargo ODD side when using the new transport drivers?


Is there a particular person who can perform the reviews to ensure that the changes are reflected properly?
 
For CI, it seems like the only the coverage jobs are removed, is this the only real difference? Just want to confirm in case I missed anything.
 
What is the expected timeline for merging all of these changes? Should they be done before or after the Cargo ODD milestones are completed?
 
There are two branchs "IntegrateVESC" and "f1tenth_dev", I assume that all of the changes in IntegrateVESC have been merged into the f1tenth_dev branch?
 
No, new transport drivers. None of the code Esteve worked on is in the new drivers.

Josh will do the reviews.

For CI, significant changes required to create Jeston image and included in the f1tenth fork.

Ideally we complete merges and have base image available by end of September.

Yes, integrate VESC can be ignored.
