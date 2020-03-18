# Collection of Autoware Members Hardware Configuration

This page intents to provide a collection of Hardware that are used for running Autoware Software. 
It is classified per ODD (Operational Design Design).

## Objectives
Several objectives are tracked:
- To be an entry point for Autoware user to get an idea about hardware type to forecast per ODD implementation
- To list hardware configurations compatible with Autoware Software per ODD
- To be a reference point for contact in Autoware
- To build a reference entry *(to be done)*  of Reference Hardware per ODD (to generalize examples)
- To map Autoware Software, Autoware Hardware per ODD

## Definition
By hardware we mean here: 
- Application Core(s): the one(s) running the Autoware applications 
- Acceleration Core(s): the one(s) on which high computes are offloaded 
- Sensors: LiDAR, Camera, Radar...

## Hardware Collection

***LIST IN-PROGRESS***

| Index | ODD | App Proc | Acc Proc | Sensors | Detailed Specs | Contact |
| ------ | ------ | ------ | ------ | ------ | ------ | ------ |
| 1 | **Road conditions**: Assuming a general urban area. There are other cars, pedestrians, traffic lights, other road signs, etc. **Geographic/Environmental conditions**: Assuming conditions under which all sensors and actuators operate normally. Autonomous driving under heavy rain, fog, snow and other hard conditions is not assumed. **Other conditions**: The 3D map and driving route are set in advance. | Intel generic CPU(i7 etc.), ARMv8 | KALRAY MPPA Bostan, Coolidge(planned) | 3D LIDAR x 1, Camera x 1, GNSS x 1 | To be provided |  Akihiko Tsukuda(a-tsukuda@esol.co.jp)|
| 2 | Not specified yet(still in feasibility study phase) | Intel generic CPU(i7 etc.), ARMv8(Renesas R-CarH3)| Vendor-specific one | 3D LIDAR x 1, Camera x 1, GNSS x 1 | To be provided | Akihiko Tsukuda(a-tsukuda@esol.co.jp)|
| 3 | Navigating difficult urban environments | AStuff Spectra (Intel) | AStuff Spectra (GPU) | GNSS, IMU , ESR, 1xCamera, 1x LiDAR | [Link](https://autonomoustuff.com/product/astuff-autoware-kit/) | Ian_Colwell |
| 4 | Test urban road, under 40km/h | PCU: ARM (NXP LS1046A) + TI (MCU). Setup can contain 2 to 3 PCU | EdgeTPU (Goolge). Planned: MPPA (Kalray), Movidius (Intel) | GNSS, IMU(Xsens), 2x front camera with diff FOV, 1x 32 line Lidar on top, 2x 16 line Lidar on top side, 5*Radar(conti) | [Link](https://github.com/autocore-ai/autocore_pcu_doc#hardware) | Cheng Chen |
| 4 | Test urban road, under 40km/h | PCU: ARM (NXP LS1046A) + TI (MCU). Setup can contain 2 to 3 PCU | EdgeTPU (Google). Planned: MPPA (Kalray), Movidius (Intel) | GNSS, IMU(Xsens), 2x front camera with diff FOV, 1x 32 line Lidar on top, 2x 16 line Lidar on top side, 5*Radar(conti) | [Link](https://github.com/autocore-ai/autocore_pcu_doc#hardware) | Cheng Chen |


## Raw list of encountered elements
This list regroups elements used, in use or planned to be used in Autoware context. ODD is not yet defined for them, but members or users are using or considering them.

- Sensors
	- Vlp 16, 32, and 128 (some have up to four 16s and one 128)
	- GMSL cameras from Nvidia
	- Novatel GPS/Imu
	- Xsens IMUs M300
	- Barraja LiDAR
	- Camera system from Hella Aglia 
	- Radars from Conti and Bosch
- Application Processors
	- Nuovo
	- Rcar H3
	- Rcar V3H
	- Quanta VN3P (*to be confirmed*)
	- Nvidia Jetson
	- Drive AGX
- Accelerators
	- MPPA Bostan
	- MPPA Coolidge