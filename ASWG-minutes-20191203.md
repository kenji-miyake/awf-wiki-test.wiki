## Attendees

- Geoffrey Biggs (The Autoware Foundation)
- Esteve Fernandez (The Autoware Foundation)
- Christopher Ho (Apex.AI)
- Sanjay Krishnan (Apex.AI
- Sandro Merkli (Embotech)
- Ryohsuke Mitsudome (Tier IV)
- Josh Whitley (AutonomouStuff)

**Minutes** Geoffrey Biggs


## Action items

- Prepare a list of contributors who can be assigned MRs to review
  - Geoff, Josh
- Provide interfaces relating planning for the workshop next week as a GitLab issue for discussion
  - Sandro


## Topics

### Tasks follow-up

- Set up native Arm CI at GitLab
  - Josh Whitley
  - **Action taken**: No way to do it with Docker images so still waiting on from information from Filipe to get it going with AWS
- Set up Arm runners in AWS
  - Filipe Rinaldi
  - **Action taken**: No update
- Announce the release plan for Autoware.AI 1.14
  - Geoffrey Biggs
  - **Action taken**: None yet, will be done after the release of 1.13
- Circulate detailed architecture sketch
  - Dejan Pangercic
  - **Action taken**: Architecture sketch provided
- Fix integration problems between Autoware.Auto and LGSVL
  - Brian Shin, Sandro Merkli
  - **Action taken**: Still waiting on information from Brian
- Elicitate ROS 2 sensor driver status
  - Esteve Fernandez, Josh Whitley
  - **Action taken**: Still need to verify the hardware that will be used on the demo
- Capture data from the AutonomouStuff carpark using available sensors
  - Esteve Fernandez, Josh Whitley
  - **Action taken**: Waiting on the above task
- Get the physical properties of the car
  - Esteve Fernandez
  - **Action taken**: No update


### Autoware 1.13 status update

- One MR awaiting approval (fixing demo launch files to match other updates)
- Will release once the above MR is approved and merged
- We need a better approach to creating the changelog for release announcements.
- 39 MRs waiting for review for 1.14
  - Clean-ups from Josh
  - Reverse driving
  - Bug fixes
- We need to set up a better system for assigning reviewers from the pool of contributors, preferably automatically.


### AVP Demo - In-person planning workshop in Palo Alto updates

- The workshop will run from 6AM (PST) for about 6 hours.
- Sanjay will provide teleconference information.


### AVP Demo - Description of detailed architecture sketch

- https://discourse.ros.org/t/autonomy-software-working-group-meeting-20191203/11690/3
- Josh: Does the Velodyne driver support multiple physical Velodynes?
  - Chris: You need to run an extra driver node for each physical Velodyne, and a fusion node to make a fused point cloud.
- Missing nodes (about half the stack):
  - NDT
  - State estimation
  - Planning
- Josh: AS is doing the vehicle interface using its closed-source SSC, which supports many vehicles but not the full range supported by Autoware.AI.
  - We will need to keep the interface generic and make an SSC-specific wrapper for that.
  - There is a lot of variation in what people want to support via their vehicle interface (e.g. SSC wants a target velocity, acceleration and curvature; there are at least two organisations interested in tank tread style), so we will need to trim down the target use cases initially.
  - The current controllers in Autoware.Auto (pure pursuit and MPC) output longitudinal acceleration and wheel angle.
  - For the AVP demo, focus on the needs of the hardware we have now, and then expand/abstract the interface in the future so we can have swappable vehicle models (both for controller and for hardware interface).
- Josh: The box marked "planner" seems like it holds a lot of stuff - world model, obstacles, semantic representation of lanes, etc. So it might be incredibly complex and we should consider breaking it down.
- Chris: Are there any existing functional safety requirements that we can use?
  - Geoff: Nothing is available currently. Operationally, Apex.AI has existing plans that will be used.