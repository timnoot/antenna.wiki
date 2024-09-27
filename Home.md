# **Welcome to the Satellite Tracker Antenna - Lis dream team wiki!**
## Introduction:
In this project, you'll learn how to build, operate, and maintain a Satellite Tracker Antenna capable of receiving signals from NOAA satellites. You will also decode the downloaded images directly from space! By following this guide, you'll gain hands-on experience with 3D modeling, mechanical parts assembly, electronics, and the software needed to track and decode satellite data.
## 3D Models and Mechanical parts
> <img src="https://github.com/timnoot/antenna/blob/main/documentation/model.png" alt="Model" width="400"/>
#### 3D models
> You can download the 3D models for 3D printing [here](https://github.com/timnoot/antenna/tree/main/3D%20models).
#### Bill of Materials
> * Stepper Motor with 47.3mm mounting (2x)
> * Arduino Nano
> * Stepper Drivers A4988 
> * Balls ⌀6 (20x)
> * Bolts M4x12 (6x)
> * Bolts with countersunk head M4x10 (2x)
> * Bolt M4x40
> * Yaghi antenna
> * Breadboard
> * Wire (1m)


## Electronics and software
#### Wiring Diagram:
> ![Wiring Diagram](https://github.com/timnoot/antenna/blob/main/documentation/electricial_diagram.png)
#### Software:
> You can find the software for the arduino in the github [here](https://github.com/timnoot/antenna/blob/main/Antenna%20Arduino%20Software/motor/motor.ino).
> After copying the code you need to upload it to the arduino in order to control it from the [Website](https://antenna-six.vercel.app/control).
<img src="https://github.com/timnoot/antenna/blob/main/documentation/website_control.png" alt="Website Control" width="500"/>

## Antenna recording and decoding
> <img src="https://github.com/timnoot/antenna/blob/main/documentation/capture.png" alt="Captured Image" width="400"/>


##### Recording software: [[sdr]]
> This is the software that will be used to record the satelite data message
##### Decoding software: [[satdump]]
> This software will be used to decode the audio recording into a satelite image

##### Website for satelite tracking: [[n2yo]]




## Legacy:
[[antenna software]](legacy document)