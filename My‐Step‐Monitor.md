
# Background

According to the World Health Organization (WHO), falling is one of the significant global public health concerns. It is estimated that around 646,000 fatal falls occur worldwide each year, making it the second leading cause of unintentional injury death. 

Furthermore, falls often lead to functional dependencies among the elderly population. The WHO Global Report on Falls Prevention in Older Age (2008) highlights that approximately 28–35% of individuals aged 65 and over experience falls each year, while this figure increases to 32–42% for those over 70 years of age. 

If they miss the best time for treatment, it will cause immeasurable consequences, and even make them have a psychological shadow and never want to stand up again.


# Introduction

These circumstances arise the urgent need of effective fall prevention measures for the health of individuals, particularly the elderly. In response to this situation, A device named My-Step-Monitor is introduced, to not only monitor the wearer's posture but also provide timely alerts in the event of a potential fall. 

Within this report, the operational principles of My-Step-Monitor, involving the functions of its various modules and the processing steps includes real-time posture monitoring, is detailed. Additionally, the judgment conditions used to distinguish between different states is described, as explanations for the processing algorithms constructed in the coding files, to ensure the accuracy and reliability in identifying posture states.


# Components

The entire device comprises four modules: Monitoring, Transmission, Processing, and Output.

The pivotal module is the monitoring module, which equips with a six-axis sensor and a set of pressure sensors. The six-axis sensor operates as gyroscope and acceleration sensor, capturing data on angular velocity and acceleration, while the pressure sensors collect information on stress variations, during movements and directional changes.

The transmission module comprises a Bluetooth module to receive data from the monitoring module, passing it to the processing module in real time. The processing module undertakes the analysis of the wearers movement status after the data is in position, maintaining a continuous monitor for changes indicative of alterations in subject posture or potential falls.

If any such changes are detected during monitoring, the device promptly dispatches message to the output module, which autonomously allocates tasks to the display unit and alarm unit based on the received message. 

This coordination realizes the functionality of continuous posture changing detection and fall alarms.
![alt text](1.png)


# Structure

## Monitoring Module

1) Six-Axis Sensor (MPU6050), positioned around the barycenter of the human body, the MPU6050 comprises:
* Gyroscope: Monitors the body's angular velocity in the x, y, and z directions.
* Acceleration Sensor: Tracks the body's acceleration in the x, y, and z directions.
Output data including angular velocity and acceleration.
Electrically connected to the transmission module, to transmit the angular velocity and acceleration data to the processing module in real time.

2) Pressure Sensor, positioned at least on the soles of the human feet, the pressure sensor includes:
* C25A: Outputs an analog signal representing pressure.
* ADS1115: Analog-to-digital converter (ADC) that converts the analog signal to digital, producing a voltage proportional to the pressure.
The C25A is connected to ADS1115, while ADS1115 connected to the transmission module, to transmit the pressure data to the processing module in real time.

## Transmission Module
* Communication Port:
and/or
* Communication Unit:
Bluetooth unit for receiving data sent by six-axis sensors and pressure sensors.

## Processing Module
Raspberry PI, electrically connected with transmission module, used to integrate data, transform data, and estimate according to data.
* Integration: Stores collected data.
* Conversion: Converts angular velocity data into degrees per second (deg/s), acceleration data into gravity (G), and pressure data into kilogram (kg).
* Judgment: Based on the acquired angular velocity, acceleration, and pressure data, estimates the body's posture, including walking, standing, sitting, and lying states.

## Output Module
Electrical connected with the processing module, to respond on the command of the processing module.
* Display Unit:
Display the current human body posture.
* Alarm Unit:
Alarm when falling occurs.


# Internal Logic

## Processing Steps
*S1,* receive the angular velocity and acceleration obtained by the six-axis sensor, and the pressure data obtained by the pressure sensor;

*S2,* pre-process, at least including conversion, the angular velocity, acceleration and pressure data;

*S3,* according to the angular velocity, acceleration and pressure data to judge the body posture;

*S4,* according to the human body posture, control the output module to respond.
![alt text](2.png)


## Judgment Conditions
1. Walking States:
The user can be estimated to be walking, according to the following conditions occur simultaneously:
* acceleration data in at least one direction exceed the threshold;
* both pressure data change for more than 40% of the threshold within 1 second.
2. Standing States:
The user can be estimated to be standing, according to the following conditions occur simultaneously:
* the acceleration data approaches 0;
* both pressure data exceed the threshold.
3. Sitting States:
The user can be estimated to be sitting, according to the following conditions occur simultaneously:
* the acceleration data approaches 0;
* at least one pressure sensor indicates less than 50% of the threshold.
4. Lying States:
The user can be estimated to be lying, according to the following conditions occur simultaneously:
* The pressure of the sole is reduced and at least less than 1/5 of the body weight;
* In a certain period of time, the angular velocity data in at least two directions changes by more than 80%;
* The acceleration data is less than the threshold.
5. Falling:
The user can be estimated to fall, according to at least two of the following conditions occur simultaneously:
* At least one pressure data exceeds the threshold value;
* The acceleration data in at least two directions exceeds the threshold value;
* At least two directions of angular velocity data produce more than 80% changes, including but not limited to fluctuations, rise or fall;
In the case of judging the user falls, the output module will alarm.
6. Dynamic processes:
The user can be estimated to be doing simultaneous detecting from previous and current posture:
* In addition to the measurement of the above movements, the product also incorporates the monitoring of dynamic processes. For example, when a user 
  falls, if our product detects that the user has stood up in the follow-up detection, the buzzer will stop sounding an alarm, and if the user is still 
  sitting or lying down after detecting the fall, the alarm will continue to sound. 
* In addition, it can monitor the user's movements from standing up to sitting, from lying down to standing, and from sitting down to lying down.

## Threshold Value




