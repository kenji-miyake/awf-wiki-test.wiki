The Autonomy Software Working Group is responsible for the overall architecture of Autoware, managing the Autoware Specification creation process, and providing a venue for discussion of topics that do not fit in another working group.

# Working group leaders

- [Josh Whitley](https://discourse.ros.org/u/JWhitleyWork) (The Autoware Foundation)
- [Geoffrey Biggs](https://discourse.ros.org/u/gbiggs) (Open Robotics)


# Working group goals

The goals of the Autonomy Software Working Group are:

1. Manage the creation of the Autoware Specification.
   - Create and maintain the specification production process and rules.
   - Manage the design of the overall architecture of Autoware.
   - Bring together the products of the specialised working groups and ensure they are cohesive.
1. Manage the development of Autoware.Auto, the reference implementation of the Autoware Specification.
   - Manage the code quality maintenance processes, such as code reviews and test coverage.
   - Coordinate cross-functionality infrastructure, such as release processes, Docker images, continuous integration infrastructure, etc.
   - Coordinate the implementations produced by the various contributors and working groups.
1. Manage Autoware.AI through to the end of its life.


# Current activities and how to contribute

## Autonomous Valet Parking hackathon and demonstration

The main activity the ASWG is currently undertaking is the creation of Autonomous Valet Parking (AVP) functionality in Autoware.Auto, with the goal of demonstrating this functionality in April, 2020.
For details of this activity, see [the dedicated AVP hackathon and demonstration wiki page](ASWG-Autonomous-Valet-Parking-hackathon-and-demonstration).


## Autoware Specification

The Autonomy Software working group is leading the creation of the Autoware Specification, and drafting a process for the specification creation and management.
This process itself will be documented as an Autoware Specification.
The process is based on the PEP process with input from the REP process (itself based on the PEP process) and the Internet Engineering Task Force's RFC process.

For more information and current works-in-progress for specifications, see the [issues](https://gitlab.com/autowarefoundation/autoware-specification/issues) and [merge requests](https://gitlab.com/autowarefoundation/autoware-specification/merge_requests) on the [Autoware Specification repository](https://gitlab.com/autowarefoundation/autoware-specification/).

The Autonomy Software working group is also driving development of Autoware.Auto to achieve the [milestones defined by the Autoware Foundation's TSC](https://gitlab.com/groups/autowarefoundation/-/milestones).

The work for the first milestone is [divided up into a set of epics](https://gitlab.com/groups/autowarefoundation/-/issues?milestone_title=Waypoint+following); look at these epics to find specific tasks that need to be done for each and find a task that you want to contribute to. Some of the epics have GitLab issues or MRs referenced, which indicates that they are being actively worked on. Others do not yet, but this does not mean they are not available for contributing to. Although each epic has an assigned driver, this does not mean that no one else can work on it. If you are interested, just start contributing discussion, code, documentation, or whatever else you can provide. Begin by commenting on an epic or issue with your interest in contributing, then get started right away; you do not need to wait for someone to agree to you contributing or to provide detailed instructions.

For a general list of things being done for Autoware.Auto, see [the project's issues overview](https://gitlab.com/groups/autowarefoundation/autoware.auto/-/issues) and [merge requests overview](https://gitlab.com/groups/autowarefoundation/autoware.auto/-/merge_requests).


# Meeting minutes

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

The Autonomy Software working group meets weekly in a time that rotates through three timezones.

To receive calendar invites to the working group's meetings, join the Autonomy Software working group's [meeting invite group](https://groups.google.com/a/autoware.org/forum/?hl=en#!forum/autonomy-software-wg-invites). Being a member of this group will ensure you receive calendar invites for all working group meetings. However you _do not_ need to be a member of this group to participate in meetings or working group activities.

You can also look at [the Autoware Foundation's events calendar](https://calendar.google.com/calendar/embed?src=autoware.org_6lol0ho5ft0217h8c60pi1fm30%40group.calendar.google.com&ctz=Asia%2FTokyo) for when the upcoming meetings will be held. If you use Google Calendar, you can subscribe to this calendar directly to have it displayed alongside your own calendar events. To do this, click the "+ Google Calendar" link in the bottom right corner of that site. Note that this will *not* add the events to your own calendar, meaning you may not receive notifications about meetings starting soon. For those not using Google Calendar, you can add the calendar to your own by downloading it as an ICS file and importing that into your calendar software.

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