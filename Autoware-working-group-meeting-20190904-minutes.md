# Attendees

- Geoffrey Biggs (Tier IV)
- Akihiko Tsukuda (eSOL)
- Ryohsuke Mitsudome (Tier IV)
- Servando German (Linaro)

**Minutes** Geoffrey Biggs

# Working group wiki move

- The working group wiki pages have been moved to a new wiki at GitLab as part of a wider reorganisation.
- https://gitlab.com/autowarefoundation/autoware-foundation/wikis/

# Working group meetings calendar

- [A Google Calendar for recording working group meetings](https://calendar.google.com/calendar/embed?src=autoware.org_6lol0ho5ft0217h8c60pi1fm30%40group.calendar.google.com&ctz=Asia%2FTokyo) of the Autoware Foundation has been created and made publically accessible.
- You can use this to keep track of when the next Autoware WG meeting is.

# Autoware Specification progress

- The repository structure is being created.
- A draft of the process will be in place in the next couple of weeks.

# Update on tasks

- https://gitlab.com/groups/autowarefoundation/-/milestones/1
- We have a significant manpower shortage that is holding up all this work.

## Data recording and storage system

- A discussion has been started at Discourse.
- https://discourse.ros.org/t/definition-of-data-recording-feature-for-autoware-auto/10495
- Main question currently is if we should integrate EDR features into Autoware, or rely on an external EDR.
  - Tier IV: Probably it needs to be a separate entity but it may need to be in the same ECU in order to get OS logs, etc. A generic EDR would not be sufficient because it would not have visibility into the ROS domain, only the CANbus data.
- Autoware should assume an EDR is not present and record everything, because this produces a simpler design than trying to make recording of CAN data, etc. optional for the case where a generic EDR is also present.

# Working group participation

- Participation in the Autoware WG is very poor.
- We need a strategy to increase participation.
- Particularly people who are assigned tasks for the milestones need to start joining.