## Reference Platform Working Group Call 5

11th Dec

### Attendees
- Yang (Linaro)
- Geoff (Tier4)
- Kenji (Tier4)
- Cheng (Autocore)

---
### Agenda
- Update by Yang
- Discuss of requirement

---
### Update by Yang
we should define a open hardware specification for autoware.
- from hardware side:
    - define what type of sensors and configuration should be supported by hardware.
    - what interfaces of hardware should be supported for sensors. 
    - Characteristics of interfaces. eq. ETH/AVB/TSN requirements for Lidar and Boards inteconnection.
    - hardware may/could be composed by multi boards/SoC, need to define what functionality of each HW.
- from system solution/software interface:
    - control domain (eq. veichle control, targeting for ASIL-D)
    - system domain (not application level, more discuss follow-up)
- from application domain:
    - asked by Silicon companys how to migrate autoware from ros/ros2 to autosar framework, including Classis/Adaptive.
    - do not develop autoware on the top of AutoSAR Adaptive/Classic, because it need to license to use.
    - define ara::autoware specification to support migration.
- testing:
    - need to define how to SIL/HIL test.
    - and also test cases.
    - different silicon's realziations may support part of autoware components, and how to test and certifie?
    - need/should define interface specifications of autoware and provide test suit to let others who realized algorithm/components by his own way to test and verify. and integrate into autoware easily.

### Discuss of requirement
- how to support DNN accelerator and Heterogeneous features of embed SoC?
    - how to unify DNN inference framework to support Autoware. different SoC realization differently.
    - how about using standardalone 3rd party inference framework as default realization? eq. TVM/NNVM which could support cross CPU/GPU/FPGA for embed.
- how to support heterogeneous core from algorithm?
    - current autoware only support CPU and CUDA.
    - from platform/system level, Autoware use PCL and OpenCV which may be accelerated for specific SoC or by OpenCL/VX. but not every algorithm autoware are using was accelerated from PCL/OpenCV.
- Docker.
    - docker can't access hardware device directly.
    - can't using DNN accelerator and Heterogeneous optimized library like FPGA/DSP and OpenCL/GPU.
    - if need to process image of multi inside docker, much data traffic of copy /image_raw.
    - Kenji suggest should support deploying solution without docker.
    - Yang suggest to investigate low level hybervisor like Xen.
- OpenCL/OpenCV/OpenMP/OpenVX/GStreamer.
    - need to define which should be supported by HW/Platform.
    - if autoware's algorithm optimized by these kind of open stardard, Silicon vendor accelerate these by hetorgeneous, will be more portable.
- about sensor type, Kenji provide a list:
    - Lidar
    - Camera
    - Stereo camera
    - GPS/RTK
    - IMU
    - Radar
    - Sonar
    - DBW/Vehicle
    - HMI
    - Radio for V2X
    - Wireless AP for internect access.
- sensor configuration and setup
    - (Kenji) depends on different senarios and different Vehicles.
    - (Yang/Kenji) we should encourage sensor providors involved and they know the based setup solution of their sensors.

