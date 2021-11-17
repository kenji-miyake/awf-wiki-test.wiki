# Operational Design Domain working group


- The Operational Design Domain Working Group is responsible for defining the Operational Design Domain (ODD) and its scenarios.
- “Building-to-building transport of cargo that will include indoor travel” was selected by TSC as the next ODD to work on.

# Working group leaders

- @Igata-ctrl Hiroshi IGATA (Tier IV)
- @lemketron Steve Lemke (LGE)

# Working group goals

- The goals of the Operational Design Domain Working Group are:

    - Design process for defining Operational Design Domain and its scenarios
    - Investigate literature on ODD definition and ODD based development
    - Create and agree upon the ODD definition template
    - Fill in the ODD template with appropriate parameters  
    - Design process for defining supporting scenarios for the ODD 
    - Investigate literature on ODD based development and Continuous Integration
    - Understand existing scenario examples and build a more comprehensive deck
    - Reach consensus on machine readable format of the scenarios
    - Write all the necessary scenarios in the machine readable format

# Achievements since July, 2020

- Identified [AWF document which describes the importance of ODD based development](https://drive.google.com/drive/folders/1nhHGuTkLIvmGyuD9dJpy-iqtxIodjwdn). 
- Literature search for ODD definition and its process.
    - One of the most important literatures was [A Framework for Automated Driving System Testable Cases and Scenarios](https://www.nhtsa.gov/sites/nhtsa.dot.gov/files/documents/13882-automateddrivingsystems_092618_v1a_tag.pdf).
- Designed [ODD for Cargo Delivery and AVP](https://docs.google.com/spreadsheets/d/1ksGOQ9U5y19nQmZ5Vx73CHHhgTwFX2fq/edit#gid=2106477006), for comparison.
- [Compared scenario description formats](https://docs.google.com/spreadsheets/d/1T974NPZdB3g_ntaWnyAGHQiUhEPUSz8y_QmGqenBo0Q/edit#gid=0).
- Reached consensus on the [simulation road map](https://drive.google.com/drive/folders/1Lwph7vy89VrDYP1x_wSS1KphEqRfP1w6) and the usage in cargo delivery development.
    - First step : Adopt Tier IV's GUI scenario editor, test runner, and planning simulator.
        - Tier IV format is based on OpenScenario 1.0 with some enhancements.
        - These tools are being made open sourced for use in Autoware community.
    - Second step : Integrate LGSVL via ZeroMQ adapter and discuss more abstract scenario formats. 
- Shared [use case scenario list](https://docs.google.com/spreadsheets/d/1aXBVfG2ZS0ZpdrXneD9oKcIVJPP_2C3MuwQoo0uIPTU/edit#gid=1448275877) from Tier IV-Yamaha factory parts delivery project ([video](https://www.youtube.com/watch?v=RvEMZ0EBYts)).
- Working group members have created the machine readable scenarios form the list and set them onto the [Gitlab repository](https://gitlab.com/autowarefoundation/operational-design-domains).
- Tier IV has open-sourced [the scenario simulation framework](https://tier4.github.io/scenario_simulator_v2/) which is used in ODD WG including GUI scenario editor, scenario runner and the planning simulator. 

# Scenario Tool Summary

* [CI/CD pipeline] cloud
    - For the official Autoware Foundation projects like Cargo Delivery
    - [The user guide](https://drive.google.com/drive/folders/1axmfeoi3jfERe21H3Ghd9Dgw5w5vQ2sj) in the ODD working group Google Driver
    - As it consumes AWS resource, the (batch) execution of the scenario simulation is managed by the ASWG lead.

* [Scenario testing framework] local
    * For other projects than the official Autoware Foundation projects like Cargo Delivery
    * [The documentation of the Scenario Testing Framework](https://tier4.github.io/scenario_simulator_v2-docs/) (OSSed from Tier IV) is on GitHub
        * [The GUI Scenario editor](https://scenario.tier4.jp/scenario_editor/restricted/). (You can create and export scenarios with this web interface.)
(You can test run (preview) the scenarios you created and exported using the scenario editor.)
        * You can install the framework (the primary tool for scenario generation in ODD working group) by following the tutorial page. ('**Build Instructions (Native mode)**' is recommended. One caveat is that you need Ubuntu 20.04 for this 'Native mode' installation of the scenario test runner, etc.)

# Meeting minutes

- (The dates are in Japanese Standard Time.)
- [2021/11/16](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/179)
- [2021/11/09](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/177)
- [2021/11/02](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/175)
- [2021/10/26](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/174)
- [2021/10/19](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/171)
- [2021/10/12](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/169)
- [2021/10/05](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/167)
- [2021/09/28](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/165)
- [2021/09/21](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/163)
- [2021/09/14](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/161)
- [2021/09/07](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/159)
- [2021/08/31](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/157)
- [2021/08/24](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/155)
- [2021/08/17](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/153)
- [2021/08/10](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/151)
- [2021/08/03](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/149)
- [2021/07/27](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/148)
- [2021/07/20](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/145)
- [2021/07/13](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/143)
- [2021/06/29](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/140)
- [2021/06/22](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/139)
- [2021/06/15](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/136)
- [2021/06/08](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/133)
- [2021/06/01](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/132)
- [2021/05/25](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/129)
- [2021/05/18](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/126)
- [2021/05/11](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/124)
- [2021/04/27](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/121)
- [2021/04/20](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/119)
- [2021/04/13](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/117)
- [2021/04/06](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/115)
- [2021/03/30](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/113)
- [2021/03/23](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/111)
- [2021/03/16](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/108)
- [2021/03/09](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/106)
- [2021/03/02](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/104)
- [2021/02/23](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/102)
- [2021/02/16](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/100)
- [2021/02/09](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/98)
- [2021/02/02](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/96)
- [2021/01/26](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/95)
- [2021/01/19](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/93)
- [2021/01/12](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/91)
- [2021/01/05](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/88)
- [2020/12/22](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/87)
- [2020/12/15](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/84)
- [2020/12/08](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/82)
- [2020/12/01](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/80)
- [2020/11/24](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/79)
- [2020/11/17](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/76)
- [2020/11/10](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/75)
- [2020/11/03](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/72)
- [2020/10/27](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/69)
- [2020/10/20](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/67)
- [2020/10/13](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/65)
- [2020/10/06](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/64)
- [2020/09/29](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/61)
- [2020/09/15](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/58)
- [2020/09/09](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/56)
- [2020/09/01](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/53)
- [2020/08/25](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/51)
- [2020/08/19](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/50)
- [2020/08/11](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/48)
- [2020/08/04](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/46)
- [2020/07/29](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/43)
- [2020/07/21](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/42)
- [2020/07/14](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/40)
- [2020/07/10](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/39)
- [2020/07/02](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/35)

* The ODD working group shared folder for discussion material is [here](https://drive.google.com/drive/folders/1nhHGuTkLIvmGyuD9dJpy-iqtxIodjwdn). Please click the ask for permission button or contact [Hiroshi Igata](mailto:hiroshi.igata@tier4.jp) if you do not have access to the folder and/or any of the files in there.

# How to participate in the working group

## Weekly meeting information

The Operational Design Domain working group meets weekly.

To receive calendar invites to the working group's meetings, join the Operational Design Domain working group's [meeting invite group](https://groups.google.com/a/autoware.org/d/forum/operational-design-domain-working-group-meeting-invitations). Being a member of this group will ensure you receive calendar invites for all working group meetings. However you do not need to be a member of this group to participate in meetings or working group activities.

You can also look at the [Autoware Foundation's events calendar](https://calendar.google.com/calendar/embed?src=autoware.org_6lol0ho5ft0217h8c60pi1fm30%40group.calendar.google.com) for when the upcoming meetings will be held. If you use Google Calendar, you can subscribe to this calendar directly to have it displayed alongside your own calendar events. To do this, click the "+ Google Calendar" link in the bottom right corner of that site. Note that this will not add the events to your own calendar, meaning you may not receive notifications about meetings starting soon. For those not using Google Calendar, you can add the calendar to your own by downloading it as an ICS file and importing that into your calendar software.

The Operational Design Domain working group may announce meetings on the [ROS Discourse in the Autoware category](https://discourse.ros.org/t/autoware-odd-working-group-call-for-participation/14986). Keep an eye on that category for meeting announcements, then simply join the meeting to participate.

## Discussion

Discussion for the Operational Design Domain working group happens in the following places.

- [#autoware-odd-wg channel](https://autoware-developer.slack.com/archives/C01CD42DSP3) in Slack
- Technical discussion should be done in the GitLab issue tracker for the project and repository in question.
- General discussion should be held in the [dedicated Autoware category at the ROS Discourse](https://discourse.ros.org/c/autoware).
- Note that the [meeting invite group](https://groups.google.com/a/autoware.org/d/forum/operational-design-domain-working-group-meeting-invitations) is not used for discussion. It is only used for managing event invitations. Discussion is disabled for this group.