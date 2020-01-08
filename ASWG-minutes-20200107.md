## Attendees

- Geoffrey Biggs (The Autoware Foundation)
- Esteve Fernandez (The Autoware Foundation)
- Sandro Merkli (Embotech)
- Angelo (Parkopedia)
- Joe Speed (ADLINK)
- Liyou Zhou (Arm)
- Adam Dabrowski (Robotec.AI)
- Josh Whitley (AutonomouStuff)
- Akihiko Tsukuda (eSOL)
- Ryohsuke Mitsudome (Tier IV)
- Christopher Ho (Apex.AI)
- Kai Neumann (Silexica)
- Sebastian (Streetscooter)
- Riko (Streetscooter)
- Brian Holt (Parkopedia)


**Minutes** Geoffrey Biggs

## Agenda

1. Follow up on [tasks from previous meetings](https://gitlab.com/autowarefoundation/autoware-foundation/issues?label_name%5B%5D=aswg_action_item)
1. AVP demo task management
   1. Review of progress
   1. Task allocations
   1. Creation of additional tasks for [Milestone 1](https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/-/milestones/23).
1. Review of the architecture for Milestone 1


## Action items

https://gitlab.com/autowarefoundation/autoware-foundation/issues?label_name%5B%5D=aswg_action_item


## Topics

### Tasks follow-up

https://gitlab.com/autowarefoundation/autoware-foundation/issues?label_name%5B%5D=aswg_action_item

- #9
  - Got an autoware.org email address now so Esteve will be able to add Josh to the AWS organisation
- #8
  - Still waiting on a response from Dejan
- #7
  - LGE have been pinged both before and after the holiday season; no response yet
- #6
  - Blocked by #8
- #2 and #1
  - #2 blocked by #9, #1 blocked by #2


### Review of the architecture for [Milestone 1](https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/-/milestones/23)

![Milestone 1 architecture](https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/uploads/cc4600c20b456ede3c441c5aa70e84ce/autoware.auto_avp_demo_milestone_architectures-Milestone_1.png)

- Correction: Will be talking to the simulator, not pacmod
- Correction to the milestone: The EKF package will not be ported; it is being replaced by robot_localization, which will be ported instead.
  - See https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/issues/179#note_261809751

Revised diagram:

![Milestone 1 architecture](https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/uploads/1470e7be577bbeb664a1f29f1dd2eb53/autoware.auto_avp_demo_milestone_architectures-Milestone_1.png)


### Review of AVP demo task progress

- #179 has changed from porting the EKF package to porting the new robot_localisation package. This work is being done in conjunction with the original maintainers of the package so it will be upstream by default.
- #172 (MPC controller node) is complete
- Not much progress due to the holiday period.


### Real-time communications channel

- A desire was expressed for a real-time communication channel to complement Discourse and GitLab.
- We already have an Autoware Slack available, although it is probably not well-advertised.
  - https://autoware.herokuapp.com/
  - See the [#committers-autoware-auto](https://autoware-developer.slack.com/archives/CMVFL7M1N) channel
- Prefer Discourse or GitLab over using Slack where possible; restrict Slack to when we need to hold a real-time conversation outside of a meeting.
- Spontaneous teleconferences are also a good option.


### Safety documentation

- The full safety documentation from Parkopedia's national project for AVP has now been published.
- We can probably reuse most of this, but it will need to be modified to meet Apex.AI's existing operational plans. Who will do this work? Parkopedia does not feel comfortable doing the changes given that Apex.AI will be running the AVP demo.
