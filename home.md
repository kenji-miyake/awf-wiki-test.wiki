# Autoware Foundation open-source projects

The Autoware Foundation manages several projects related to self-driving vehicles.
The most well-known is [Autoware.AI](https://gitlab.com/autowarefoundation/autoware.ai), the first generation of the Autoware open-source framework for self-driving vehicles.
[Autoware.Auto](https://gitlab.com/autowarefoundation/autoware.auto) is the next generation of Autoware, built on ROS 2 and following best practices and standards with an eye to being as production-ready as possible for an open-source project.

Forming the foundation of these projects is the [Autoware Specification](https://gitlab.com/autowarefoundation/autoware-specification), which defines what Autoware is and enables multiple implementations, both open- and closed-source, to be compatible.


# Project structure

The Autoware Foundation's open-source project structure is based on [the technical governance structure of the Apache Foundation](https://www.apache.org/foundation/governance/#technical).

## Technical Steering Committee

The Technical Steering Committee, made up of representatives of the premium members of the Autoware Foundation, sets the technical direction for Foundation activities.
For the software projects, this generally involves setting technical milestones to be achieved and the order in which to achieve them.


## Project Management Committee

The Autoware Foundation's open-source projects are overseen by the Project Management Committee (PMC).
The PMC is responsible for selecting committers and for approving a release of the project.
The PMC is also responsible for providing progress updates to the TSC in its monthly meetings.

Currently the Autoware Foundation only has one PMC overseeing all projects.
However as the number of projects grows, we expect to also grow the number of PMCs to match.

The current members of the Project Management Committee are:

- Geoffrey Biggs (Tier IV, Inc.) @gbiggs
- Esteve Fernandez (Apex.AI) @esteve


## Committers

The committers are those who have been selected by the PMC to act as day-to-day maintainers of a project.
Committers perform the following tasks.

- They have write access to the project's repository, allowing them to accept and merge Merge Requests (MRs) from contributors and other contributors.
- They determine the roadmap for the project, in terms of what should be in each release, when the release should be made, and what the deadlines are for MR submission, MR acceptance, code freeze, etc.
- They flesh out issues and tasks so that there is a ready supply of tasks for committers and contributors to work on.

The committers for one project are not necessarily committers for another project.

The committers for a project are selected by that project's PMC.
Usually the PMC chooses committers based on having shown a high level of commitment to a project through a history of valuable contributions.
The exact criteria that a PMC uses to choose committers varies based on the style and needs of each project.


## Contributors

Contributors are anyone else involved in a project.
There is no formal process for becoming a contributor.
Simply propose a bug fix or file an issue and you are not a contributor.
Contributors vary greatly in their degree of commitment to a project.
While some may be very dedicated, making contributions every day, others may send in one bug fix and never make another contribution, or may contribute by helping others with problems on the ROS Answers site or writing documentation.
All types of contributors are equally valuable to our open source projects and we encourage anyone to make any level of contribution they see fit, based on their own skills and available time.


# Autoware Foundation events calendar

The [Autoware Foundation events calendar](https://calendar.google.com/calendar/embed?src=autoware.org_6lol0ho5ft0217h8c60pi1fm30%40group.calendar.google.com&ctz=Asia%2FTokyo) provides a schedule of upcoming events hosted by the Autoware Foundation.

The calendar is [also available in iCal format for import into most calendar tools](https://calendar.google.com/calendar/ical/autoware.org_6lol0ho5ft0217h8c60pi1fm30%40group.calendar.google.com/public/basic.ics).


# Working groups

The Autoware Foundation's activities are managed at a low level by several working groups.
These working groups produce and maintain the documents that make up the [Autoware Specification](https://gitlab.com/autowarefoundation/autoware-specification/).
They also guide and contribute to development of the [Autoware reference implementation, Autoware.Auto](https://gitlab.com/autowarefoundation/autoware.auto).

There is no formal membership of a working group.
If you wish to participate, choose a working group from the list below and join its next meeting.

Each working group has two leaders.
The leaders are there to act as facilitators and administrators.
They are responsible for organising working group meetings, taking minutes, and ensuring that each meeting proceeds smoothly.
Working group leaders will not act as dictators.
Technical decisions are taken by consensus, not by the leaders making a decision for all.

In general, working groups will work via the ROS Discourse and via GitLab issues and merge requests.
Most technical discussions are expected to happen in these locations (with a bias towards GitLab for more in-depth technical discussions and any decision making).
Working groups can and do hold regular teleconferences as a way to speed up discussions and keep all interested parties up to date on recent activities.

## Working group list

The currently active working groups are:

- [Autonomy software working group](autonomy-software-working-group) (core working group for software)
- [Autonomy hardware working group](autonomy-hardware-working-group) (core working group for hardware)
- [Maps and routing working group](maps-and-routing-working-group) (special-topic working group)

Some working groups are currently inactive. While inactive, their subject area is covered by one of the existing working groups.
A working group may be reactivated if its topics begin swamping another working group's time.
The currently inactive working groups are:

- [Vehicle interfaces working group](vehicle-interfaces-working-group)
- [Simulators working group](simulators-working-group)

See [this page](working-group-leader-responsibilities) for a description of the responsibilities of working group leaders.

## Working group meetings calendar

See the [Autoware Foundation events calendar](https://calendar.google.com/calendar/embed?src=autoware.org_6lol0ho5ft0217h8c60pi1fm30%40group.calendar.google.com&ctz=Asia%2FTokyo) for the schedule of upcoming working group meetings.

The calendar is [also available in iCal format for import into most calendar tools](https://calendar.google.com/calendar/ical/autoware.org_6lol0ho5ft0217h8c60pi1fm30%40group.calendar.google.com/public/basic.ics).

## Starting a new working group

In general, anyone is welcome to propose a new working group to the Autoware Foundation's TSC.
However, to prevent dividing discussion unnecessarily we prefer not to start a new working group for a topic unless that topic is flooding one of the existing working groups.
If you feel that a particular topic needs to be discussed, begin by raising it one of the two core working groups (depending on if it is software- or hardware-related).
If the discussion time in that working group's meeting is not enough, then propose to the TSC that a new working group is formed for that topic.

If you propose a working group, it is generally assumed that you will be the leader of that working group.
See [this page](working-group-leader-responsibilities) for a description of the responsibilities of working group leaders.
A working group must have a minimum of one leader.
However, in order to ensure the working group remains active even if a leader becomes temporarily unavailable, we prefer that each working group has at least two leaders.
The leader(s) of a working group do not need to be TSC representatives or even Autoware Foundation member employees.
We do require, though, that at least one TSC representative is regularly attending the working group meetings in order to provide the activity reports to the TSC.