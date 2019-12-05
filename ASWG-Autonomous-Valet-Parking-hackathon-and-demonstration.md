# Autonomous Valet Parking functionality

The Autonomous Valet Parking functionality will provide the capability to automatically drive a car from a drop-off location (such as a carpark entrance) to a specified park, park the car, and then drive to a pick-up location upon request.
This functionality will be performed at Level 4 autonomy, meaning a driver will not need to be present in the car.

# Development plan

The functionality is being developed according to five development milestones, each of which builds on the previous to provide increasingly complex autonomous valet parking capability.

The current target is [Milestone #1, "Waypoint following"](https://gitlab.com/groups/autowarefoundation/-/epics/2).

1. [Capabilities milestone 1: Waypoint following](https://gitlab.com/groups/autowarefoundation/-/epics/2)
1. [Capabilities milestone 2: Parking the car (single-level, empty)](https://gitlab.com/groups/autowarefoundation/-/epics/3)
1. [Capabilities milestone 3: Parking the car (single-level, occupied)](https://gitlab.com/groups/autowarefoundation/-/epics/4)
1. [Capabilities milestone 4: Parking the car (single-level, with pedestrians)](https://gitlab.com/groups/autowarefoundation/-/epics/5)
1. [Capabilities milestone 5: Parking the car (multi-level, with pedestrians)](https://gitlab.com/groups/autowarefoundation/-/epics/6)


# Development management

The AVP hackathon and demonstration is being managed by the Autonomy Software Working Group.
Anyone who is commited to providing something for the demonstration, or anyone who is interested in participating, should [join the ASWG's weekly meeting](https://gitlab.com/autowarefoundation/autoware-foundation/wikis/Autonomy-Software-working-group#how-to-participate-in-the-working-group). For meeting times, see [the Autoware Foundation's events calendar](https://gitlab.com/autowarefoundation/autoware-foundation/wikis/home#autoware-foundation-events-calendar).


# Planning workshop

On December 10th, 2019, the Autoware Foundation is conducting a one-day workshop led by the Autonomy Software Working Group and hosted by Apex.AI in Palo Alto, California.

The goals of this workshop are:

1) Plan in detail the development activities and monthly milestones for a successful AVP hackathon and demo in April 2020 (see below)

2) Design the system architecture to the point of node allocations

This will be planned for an early morning (in Los Angeles) start, beginning at 6AM local time to accommodate those from European and East Coast time zones who wish to join remotely better.
To join remotely, you can use the following teleconference information:

```
Zoom Meeting
https://zoom.us/j/719194905
Meeting ID: 719 194 905

One tap mobile
+16699006833,,719194905# US (San Jose)
+19294362866,,719194905# US (New York)

Dial by your location
        +1 669 900 6833 US (San Jose)
        +1 929 436 2866 US (New York)
Meeting ID: 719 194 905
Find your local number: https://zoom.us/u/aGXaGHcyX
```

On the same day, Apex.AI is hosting an evening [Autoware meetup](https://www.meetup.com/Mountain-View-Autoware-Meetup/).
The meetup is a local event and will not be broadcasted.
Attendees at the planning workshop are most welcome to attend.


# Demonstration and hackathon

The Autoware Foundation plans to demonstrate the AVP functionality on the 24th of April, 2020 in Palo Alto, California.
In the week leading up to this demonstration, a hackathon will be held in Palo Alto from April 20th to April 23rd, to polish off the demo and handle any final tasks.

## Goals

The goal of the hackathon is to *polish off* the Autonomous Valet Parking use case functionality and finalise getting it working on a real vehicle.

Because it is not feasible to be implementing self-driving functionality within four days, the intention is to have the necessary functionality in Autoware.Auto completed before the hackathon starts.
A simulation of the demonstration location in the LGSVL simulator will be used for testing and development by most developers prior to the hackathon.

The AVP demonstration is aiming to achieve [Capabilities milestone 4](https://gitlab.com/groups/autowarefoundation/-/epics/5).

## Schedule and location

The hackathon will take place over five days in the week of April 20th, 2020.
The first four days will be dedicated to finalising the demonstration and fixing any remaining issues in Autoware.Auto.
The final day will be the demonstration itself.

The hackathon will be held at Apex.AI's office in Palo Alto, California.
The demonstration itself being held at the AutonomouStuff parking lot, which is about ten minutes' (manual) drive away.

## Planned software

- The Velodyne driver will be the one developed originally for Autoware.Auto by Apex.AI and being pushed to the `ros-drivers` repository for ROS 2.
- Localisation will be performed using the deterministic NDT implementation currently being proposed for Autoware.Auto by Apex.AI.
- Obstacle detection will be based on the euclidean clustering implementation present in Autoware.Auto.
- Planning will use a planner provided by Embotech.
- Motion control will use a deterministic implementation of MPC provided by Christopher Ho and Apex.AI.
- The vehicle interface will be provided by AutonomouStuff, who have just recently completed a ROS 2 version of their PACMod driver and considering a port of their Speed and Steering Control software stack.
- The map format used will be OpenDrive.
- Safety will be achieved via an emergency stop, due to the low speed.

## Hardware platform

The hackathon and demonstration will be performed using Apex.AI's Lexus.
This SUV has two Velodyne 16s mounted front and back for localisation and obstacle detection, an advanced GPS/IMU sensor, and a Nuvo computer.


# Discussion of the AVP hackathon and demonstration

Discussion about the above plans is held at the ROS Discourse and in GitLab issues on the [Autoware.Auto projects](https://gitlab.com/autowarefoundation/autoware.auto).
Initial discussion is in [this thread](https://discourse.ros.org/t/autoware-auto-autonomous-valet-parking-hackathon-and-demonstration-april-2020/11399).
Technical discussion should be held in the [GitLab issues for the Autoware.Auto projects](https://gitlab.com/autowarefoundation/autoware.auto) while more casual discussion should be held in [the Autoware category of the ROS discourse](https://discourse.ros.org/c/autoware).