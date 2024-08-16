## Overview
In this project I will be designing a system to monitor an area for an end user. This will be constructed with raspberry pi 4B+ in conjunction with a USB camera to make a closed circuit television (CCTV) system. This is motivated by influx of IOT systems in the home and how many people can currently utilize these systems to perform a multitude of at home tasks. This along with the mass increase of people ordering packages to their homes or having babies/pets in other rooms could serve some use to end users. These use cases include but are not limited to the following. 
* Pet monitoring when away from home
* Security cameras for home delivery
* Baby monitors
* Garden/Plant monitors 
* General use
A simple diagram of the system is shown below. 
![](https://github.com/cu-ecen-aeld/final-project-oladipo001/blob/main/Project_Diagram.png)

## Target Build System
The target build system for this project will be Buildroot.

## Hardware Platform
I intend to utilizes a Raspberry PI 4B+ for this project.  This is a very versatile platform and has been very useful to me and countless other engineers so the support for this platform is widely adopted. Further specification about this device can be found here https://www.raspberrypi.com/products/raspberry-pi-4-model-b/specifications/. 

I also plan to use a Logitech C270 webcam. The data for this webcam can be found here https://docs.rs-online.com/fb8a/0900766b8154c932.pdf.

## Open Source Projects Used
As of now I do not intend to use any opensource projects on this submission. 

## Previously Discussed Content
I intend to use part of the Buildroot documentation that was in earlier parts of this course. I will also be using some information I learned from other courses in how to develop code in both C and C++ with OpenCV. From this baseline I will develop new features to add utility to this project.

## New Content
I plan to examine how to connect a screen and a camera to the raspberry pi system to run in an efficient manner. In these situations it will be important to have a constant stream of data that would not fail until the system is called to cancel the camera itself. If necessary it would also be useful to display some time and date data as these camera are primarily for important data transfer to the user. 

## Shared Material
I will be using some of the information I learned in the ECEA 5318 class. The final project in this class involved developing a camera driver on a real time system. I will be developing a typical camera driver rather than a real time system as there are no time constraints that will be on this system.

I also found a useful open source project for building OpenCV in buildroot on a Linux based system. I based some of the code I used to build the project off of this repository. 

This repository is hosted at (https://github.com/erstrom/buildroot-opencv)

## Source Code Organization
Buildroot Repository will be hosted at: (https://github.com/cu-ecen-aeld/final-project-oladipo001)

Camera Driver Repository will be hosted at: (https://github.com/oladipo001/Camera-Driver) 

### Team project members:
Oluwaseun Ladipo

### Schedule Page
(https://github.com/users/oladipo001/projects/3)
