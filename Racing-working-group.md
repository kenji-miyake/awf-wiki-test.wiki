The Racing Working Group was established to lead the development of the integration of Autoware.Auto to autonomous racing environments. This working group is open to anyone that is related to autonomous racing and provides knowledge in this field, including those who are not members of the Autoware Foundation.

# Working group leaders

* [Christian John](https://www.linkedin.com/in/christianjohn1/) (Tier.IV)
* [Johannes Betz](https://joebetz.science/) (University of Pennsylvania)

# Working group goals

The goals of the Racing Working Group are:

1. Bring the Autoware.Auto autonomous driving software stack to autonomous race vehicles like the [F1TENTH racecar](https://f1tenth.org/) or the [Indy Autonomous Challenge (IAC) racecar](https://www.indyautonomouschallenge.com/).
2. Create Simulation environments (race vehicles, race tracks) that enable virtual testing of autonomous racecars.  
3. Develop new algorithms for the Autoware.Auto software that operate an autonomous vehicle at at high speeds in racetrack environments. This includes the following:
    * Object detections for speeds up to 300 km/h
    * Visual localization methods for localize the vehicle on racetracks with little landmarks for speeds up to 300 km/h
    * Multi Vehicle path planning
4. Develop new algorithms for the Autoware.Auto software that operate an autonomous vehicle at the limits of handling at high speeds in adversarial scenarios. This includes the following:
    * Raceline generation (Minimum curvature, minimum time)
    * Behavior planner that reacts to race rules
    * High dynamic path planner for overtaking manoeuvres hat high speeds and high accelerations
    * Multi vehicle Interaction and aggressive driving
    * Balancing safety and performance
5. Evaluate Autoware.Auto on high performance autonomous vehicles that operate on the limits of the vehicle dynamics at high speeds in adversarial scenarios.  
6. Create new small-scale hardware platforms (1:10 scale) that enable testing of Autoware.Auto and its functionalities faster than on classical passenger cars.  
7. Create University training programs that will teach ROS2 and Autoware.Auto in the context of autonomous racing. These programs are open source and will provided on the openEDX platform [F1TENTH Courses](https://courses.f1tenth.org/dashboard).  
8. Provide support for international hackathons and racing events where small-scale vehicles race against each other.


# Current activities

* Software: The Racing Working Group is currently working on the development of the Autoware.Auto integration on the F1TENTH vehicle. This includes the development of all relevant ROS2 drivers for the F1TENTH vehicle, the development of the Autoware.Auto Interface for F1TENTh and the testing of Autoware.Auto on the vehicle. 
* Hardware: The Racing Working Group is currently working on the development of a cheaper version of the 1:10 scale vehicles. This includes the integration and testing of cheaper hardware on a new 1:10 scale platform.
* Autoware Hackathon: 

For more information and current works-in-progress, see the milestones and corresponding Issues on [Gitlab](https://gitlab.com/autowarefoundation/autoware.auto/AutowareAuto/-/milestones).

# Results and Achievements:

* [F1TENTH vehicle as Standard Platform](https://f1tenth.org/build.html): We provide the Bill of Material and an in-depth build manual (slides, videos) to set up a small-scale autonomous racing vehicle. This vehicle is the standard testing platform for Autoware.Auto, is allowed to race in racing events and is the baseline for further developments.

* [Racing ODD Definition](https://drive.google.com/file/d/1ksGOQ9U5y19nQmZ5Vx73CHHhgTwFX2fq/view?usp=sharing): This file includes a high level definition of what we need to take care about when it comes to autonomous racing with Autoware.Auto. We define the possible physical infrastructures, operation limits, possible objects to detect etc. This is compliant to other Autoware.Auto ODDs and creates a machine readable file for the automatic generation of test scenarios. 

* [Racing in SVL Simulator](https://www.svlsimulator.com/): The SVL simulator enables the simulation of racing vehicles (F1TENTH, IAC racecar) as well es different racetrack environments (Indianapolis Motor Speedway, Indianapolis Motor Speedway 1:10 scale, DiY Robocar Circuit Launch)

* [WORK IN PROGRESS: Autoware.Auto for F1TENTH](https://gitlab.com/f1tenth-official/AutowareAuto/-/tree/f1tenth_dev): This is the development repository for Autoware.Auto on F1TENTH that includes all necessary files. This repository is under heavy development and currently in the Status "Work in Progress".


# Meeting minutes

* [2021/11/04](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-20211104)
* [2021/10/14](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-20211014)
* [2021/10/07](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-20211007)
* [2021/09/30](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-20210930)
* [2021/09/17](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-20210917)
* [2021/09/09](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-20210909)
* [2021/09/02](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-20210902)
* [2021/08/26](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-20210826)
* [2021/08/19](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-202108019)
* [2021/08/05](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-20210805)
* [2021/07/29](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-20210729)


# Get Started on Autonomous Racing

Autonomous Racing is a special application in the field of autonomous driving. Different researchers around the world developed algorithms for driving autonomously at the dynamic limits. To get started in the field of autonomous racing we are recommending the following literature and code repositories:

* [Learn to Drive (and Race!) Autonomous Vehicles?](https://www.youtube.com/watch?v=cb2ogjrp6u4&list=PL7rtKJAz_mPfco1w8SBygmroa27TyFSLy&index=1). This education lecture was made for the Embedded Systems Week 2021 and gives a short introduction about Autonomous Driving and Racing. [Code is provided](https://github.com/f1tenth/ESweek2021_educationclassA3) for three different algorithms that will race an F1TENTH car in the F1TENTH gym.

* [What we can learn from autonomous racing?](https://www.researchgate.net/publication/327892743_What_can_we_learn_from_autonomous_level-5_motorsport_chassistech_plus). This paper gives a high-level overview why autonomous motorsport is interesting for R&D. This explains both the challenges and the opportunities we have by solving the problem of autonomous racing.

* [Optimal Raceline Generation](https://github.com/TUMFTM/global_racetrajectory_optimization). A racecar needs to follow an optimal raceline to be as fast as possible. This repository includes an optimization algorithm for a minim curvature and minimum time optimization.

* Racetrack Database: To run an autonomous vehicle on a racetrack you need to have data about the racetrack layout. We provide the racetrack layouts (2D representation) of international racetracks for normal scaled vehicle and 1:10 vehicles:
   * [Racetrack Database (Normal Scale)](https://github.com/TUMFTM/racetrack-database)
   * [Racetrack Database (1:10 Scale)](https://github.com/f1tenth/f1tenth_racetracks)

# How to participate

The Racing Working Group is meeting every Thursday virtually where you can join via Zoom. Have a look in the [Autoware Calender](https://calendar.google.com/calendar/u/0/embed?src=autoware.org_6lol0ho5ft0217h8c60pi1fm30@group.calendar.google.com&ctz=Asia/Tokyo) to get the times of the meeting.