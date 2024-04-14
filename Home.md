# Welcome to the My-Step-Monitor Wiki!

Here you can find our project description as well as guidance on setting up a 'MyStepMonitor' on your own Raspberry Pi! Have fun with the codes and sensors!
## Product Logo
![](https://img12.360buyimg.com/ddimg/jfs/t1/235743/32/15929/56156/661bf260Fd5f28037/0841e4a1a2b0e07e.jpg)

## Project Description

- This is a course project for University of Glasgow ENG5220 (Realtime Embedded Programming), developed based on the Raspberry Pi 3B+ with the latest Raspbian OS (bookworm).
- The main idea of this project is to develop a real-time event-driven device which monitors posture changes, especially for the elderly and patients. This project aims to provide in-time alerts to the caregiver when the wearer falls or suddenly lies down.

## Main feature
 - Precision: The six-axis sensor MPU6050 is equipped with a serial clock signal pin, enabling real-time motion sensing. With its embedded gyroscope and acceleration sensors, angular velocity and acceleration along the x, y, and z directions are able to be calculated.
 - Powerful: Additionally, the MPU6050 integrates a thermometer and a digital motion processor. The collected data is stored in the internal registers and can be conveniently accessed through the serial data portal.
 - Realtime: Working frequencies of the gyroscope and acceleration sensor reaches a maximum of 8,000 Hz and 1,000 Hz respectively, contributing to relatively low latency and facilitating a real-time monitoring and ensuring an accurate processing of motion-related information.
