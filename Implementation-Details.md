# Hardware Implementation
Follow our instructions here to connect conpoments on your Raspberrypi and test it before use.
## Hardward Connection
As we discuss in the setting up session, we use PIGPIO library as WiringPI is old now, we need find both the physical pin and the PIGPIO pin in order to make hardware working and complete the programming.
### Buzzer

### MPU6050

### Pressure Sensor

### LCD

### ADS1115

## Hardware Testing
## Video of Final Product
# Software Development
The code of this project is structured, divided up in several classes, such as class buzzer, class MPU 6050, class LCD, class ADS1115, class IPC, class Threads_Response, class_posEstimation. Also, the processing of events is achieved by waking up threads, callbacks, signals and timers, realising its real-time function. 

## Class Diagram
![](https://img12.360buyimg.com/ddimg/jfs/t1/235644/38/16046/53153/661bd8cfF6a502999/f900283013fee4b2.jpg)

## Signal Acquisition 
Read data from MPU6050 and from the ADC module connected to pressure sensor. 
* For MPU6050, it first initializes PIGPIO (a GPIO control library for Raspberry Pi), then initializes I2C communication and enables the MPU6050.
`readMPU6050(uint8_t reg, uint8_t *data, int len)` 
This method is used to read data from the specified register of the sensor.
Finally, we got the raw acceleration and gyroscope data.
* For pressure sensor, it connects with ADS1115 to read data. The ADS1115 is a useful device for interfacing analog sensors with digital systems, providing accurate and reliable measurements of analog signals. First, set up the ADS1115's configuration registers to select the channel you want to read, set the gain and data rate, etc. `ADS_measure(uint16_t mux, uint16_t pga, uint16_t dr) ` 
Then you can read the data from the conversion register. The method first sets the configuration register of the ADS1115, then starts a conversion, waits for the conversion to complete, and finally reads the conversion result. The conversion result is a 16-bit integer representing the voltage of the analog input.
## Signal Processcing
After obtaining raw data from sensors, we need further process the data to be more available to use.
* For MPU6050, we need convert the raw data to practical data `convertAccel(int16_t raw)` `convertGyro(int16_t raw)` These two methods are used to convert raw acceleration and gyroscope data into actual acceleration (unit: g) and angular velocity (unit: degrees/second). `return raw / 16384.0; // +-2g` `return raw / 131.0; // +-250` The raw data are 16-bit signed integers, converted by dividing by a specific value (16384 for acceleration, 131 for gyroscope).
* For pressure sensor, from the output, we intend to observe both the pressure value and the voltage value. First, check whether the read data is greater than 32768 `ret0 = ret0 > 32768 ? 0 : ret0;`. If so, set the data to 0. This is because the ADS1115 is a 16-bit analog-to-digital converter, so its data range is -32768 to 32767. Next, convert the read data into voltage `double ret_v0 = (ret0*2.048)/32768;`. This is accomplished by multiplying the data by the voltage range (2.048V) and then dividing by 32768. This will give you a floating point number representing the voltage.

After completing the above two sets of programs, we will connect the physical object with the Raspberry Pi, test the implementation of the function, and modify the code. Finally, wrap the device, including LCD and buzzer, simplying code structure.
## Idea of Main Structure
Briefly, set up four threads, the first two of which call their corresponding main functions, are responsible for sensor readings and send signals to the message queue. The third is the verdict thread, which receives the message queue, makes a verdict according to the main program, and sends the numeric value. The fourth thread reads the value, calls the callback function, and responds.
### Threads Design
In C++, multithreading allows concurrent execution of different parts of a program, making efficient use of the CPU. Threads are lightweight processes within a single process. 
Main function mainly creates four threads and performs corresponding tasks, and then waits for all threads to complete.
* `std::thread t1(main_MPU6050);`Creates a new thread t1 and runs the main_MPU6050 function on this thread. When this thread is triggered, MPU6050 will send the real-time monitored data (processed acceleration rate and angular rate).
* `std::thread t2(main_C25A); `Creates a new thread t2 and runs the main_C25A function on this thread. When this thread is triggered, pressure sensor module will send the real-time monitored data (processed voltage value and pressure value).
* `std::thread t3([&](){ J.Receive_Send(); });` Creates a new thread t3 and runs Receive_Send method on this thread for judgment code. When this thread is triggered, will receive the real-time monitored data from sensors(processed acceleration rate, angular rate, voltage value, pressure value) and judge user postures according to the code, then send out posture change signal to response session. Here we adopt IPC communication method to send and receive data, we will discuss it later.
* `std::thread t4([&](){ R.Read(); });` Creates a new thread t4 and runs Read method for response code on this thread. When this thread is triggered, receive the posture change signal from judgment session (SIT, STAND, FALL, RISE, LAY, SIT2LAY, STAND2SIT, STAND2LAY,). Then callback the buzzer and the function of the LCD to complete different responses conditionally.
### Callback Design

## Judgment Section
Then, create judgment session in the main function, logic is discussed in the last session.
## Response Section
Made up of buzzer and LCD to alarm and display, between them, we create virtual address for LCD.
## Communication
* Create class called `IPC`, which is used for Inter-Process Communication (IPC). It uses the System V message queue, an inter-process communication mechanism in Unix and Unix-like systems such as Linux. It allow data to be passed between different processes through message queues.
* Modify codes for MPU6050 and pressure sensor module to test, to realize this function, essentially reads a measurement from a device, sends the measurement to a message queue, and displays the measurement on the console. 
* Define a function called `Receive_Send`, which is a member function of the `Judgment` class. The main task of this function is to receive data from two message queues (MPU6050 and pressure sensor module), perform some processing, call the `posEstimation` method to estimate the position and store the estimation result in `posChange`. Displays this result on the console. Then send the processing results to the third message queue.
* Define a function called `Read`, which is a member function of the `Response` class. The main task of this function is to receive data from a message queue. If the reception is successful and the message type is correct, the data in the message is converted into a value of the `POS_CHANGE` enumeration type and stored in `posChange`. Then, call the `trigger_buzz_lcd` method, passing in `posChange` as a parameter. This method will control the buzzer to sound different sounds based on the value of `posChange`, and display the corresponding message on the LCD display.

