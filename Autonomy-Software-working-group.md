The Autonomy Software Working Group is responsible for the overall architecture of Autoware, managing the Autoware Specification creation process, and providing a venue for discussion of topics that do not fit in another working group.

# Working group leaders

-  Ryohsuke Mitsudome (The Autoware Foundation, TSC Chair)
- Bonolo Mathibela (The Autoware Foundation, Project Manager)
- Autoware.Auto contributors [list](https://docs.google.com/spreadsheets/d/1j0SeCbPr3Kh1dY1n0P96QFP-CJLfZcBFTEp1g9nXE2c/edit?usp=sharing)

# Working group goals

The goals of the Autonomy Software Working Group are:

1. Manage the development of Autoware.Auto, the reference implementation of the Autoware Specification.
   - Manage the code quality maintenance processes, such as code reviews and test coverage.
   - Coordinate cross-functionality infrastructure, such as release processes, Docker images, continuous integration infrastructure, etc.
   - Coordinate the implementations produced by the various contributors and working groups.
1. Manage Autoware.AI through to the end of its life.


# Current activities and how to contribute

## Autonomous Valet Parking hackathon and demonstration

The first completed ODD was the creation of Autonomous Valet Parking (AVP) functionality in Autoware.Auto.
For details of this activity, see [the dedicated AVP hackathon and demonstration wiki page](ASWG-Autonomous-Valet-Parking-hackathon-and-demonstration). To run the demos visit [our documentation page](https://autowarefoundation.gitlab.io/autoware.auto/AutowareAuto/avpdemo.html).

## Autonomous Cargo Delivery demonstration
The main activity the ASWG is currently undertaking is the creation of Autonomous cargo delivery functionality, with the goal of demonstrating in December 2021. 
- Cargo ODD [vehicle platform progress](https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/-/issues/1203)
- Cargo ODD [data gathering progress](https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/-/issues/1141)
- Cargo ODD [simulation environment creation](https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/-/issues/1365)
- Cargo ODD [architecture](https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/-/issues/1117)
- Cargo ODD [feature list](https://docs.google.com/document/d/1KJis_1HLp-h5-6t5QK03s81dja6bBbuvcpgTXnw433Q/edit?usp=sharing)
- Cargo ODD [work breakdown structure](https://docs.google.com/drawings/d/1K0coSBBSRPp9ggQQSm0mEWkfhROw9J7TK2T6_e_djMg/edit?usp=sharing)
- Autoware.Auto [contributors list](https://docs.google.com/spreadsheets/d/1j0SeCbPr3Kh1dY1n0P96QFP-CJLfZcBFTEp1g9nXE2c/edit?usp=sharing)
- Cargo ODD [pointcloud map](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/162#note_682809266) and [overhead route](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/162#note_682811734)

## ASWG Work Items

The Autonomy Software working group drives development of Autoware.Auto to achieve the [milestones defined by the Autoware Foundation's TSC](https://gitlab.com/groups/autowarefoundation/-/milestones). For a general list of things being done for Autoware.Auto, see [the project's issues overview](https://gitlab.com/groups/autowarefoundation/autoware.auto/-/issues) and [merge requests overview](https://gitlab.com/groups/autowarefoundation/autoware.auto/-/merge_requests).


# Meeting minutes

For the latest meeting minutes, please look at the [issues with the `aswg_meeting` label](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues?scope=all&state=all&label_name[]=aswg_meeting).

- [2020/01/14](ASWG-minutes-20200114)
- [2020/01/07](ASWG-minutes-20200107)
- [2019/12/17](ASWG-minutes-20191217)
- [2019/12/03](ASWG-minutes-20191203)
- [2019/11/27](ASWG-minutes-20191127)
- [2019/11/06](Autoware-working-group-minutes-20191106)
- [2019/11/01 (ROSCon meeting)](Autoware-working-group-minutes-20191101)
- [2019/09/18](autoware-wg-minutes-20190918)
- [2019/09/04](autoware-wg-minutes-20190904)
- [2019/08/22](autoware-wg-minutes-20190822)
- [2019/08/07](https://discourse.ros.org/t/autoware-working-group-meeting-20190807/10169/4)
- [2019/07/16](https://discourse.ros.org/t/autoware-working-group-call-for-participation/9786/2)


# How to participate in the working group

## Weekly meeting information

The Autonomy Software working group meets weekly in a time that rotates through three timezones. For meeting information, see the [the Autoware Foundation's events calendar](https://calendar.google.com/calendar/embed?src=autoware.org_6lol0ho5ft0217h8c60pi1fm30%40group.calendar.google.com&ctz=Asia%2FTokyo) for when the upcoming meetings will be held. If you use Google Calendar, you can subscribe to this calendar directly to have it displayed alongside your own calendar events. To do this, click the "+ Google Calendar" link in the bottom right corner of that site. Note that this will *not* add the events to your own calendar, meaning you may not receive notifications about meetings starting soon. For those not using Google Calendar, you can add the calendar to your own by downloading it as an ICS file and importing that into your calendar software.

The Autonomy Software working group may announce meetings on the [ROS Discourse in the Autoware category](https://discourse.ros.org/c/autoware).
Keep an eye on that category for meeting announcements, then simply join the meeting to participate.

## Software projects

Autoware.AI lives in a collection of GitHub repositories under [the Autoware.AI organisation](https://github.com/Autoware-AI).

Autoware.Auto lives in a collection of GitLab repostories under [the Autoware.Auto group](https://gitlab.com/autowarefoundation/autoware.auto).

Both projects are fully open-source and welcome contributions from anyone.
Open an issue against the appropriate project to request a feature or open a merge request to add a new feature or fix a bug.

## Discussion

Discussion for the Autonomy Software working group happens in the following places.

- Technical discussion about particular features and bugs should be done in the GitLab issue tracker for the project and repository in question. See [the software project groups](#software-projects) for where these live.
- General discussion should be held in the [dedicated Autoware category at the ROS Discourse](https://discourse.ros.org/c/autoware).
- Note that the [meeting invite group](https://groups.google.com/a/autoware.org/forum/?hl=en#!forum/autonomy-software-wg-invites) is **not** used for discussion.
  It is only used for managing event invitations.
  Discussion is disabled for this group.