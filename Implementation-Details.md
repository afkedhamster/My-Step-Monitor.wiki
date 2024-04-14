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
## Signal Acquisition 
Read data from MPU6050 and from the ADC module connected to pressure sensor. 
* For MPU6050, it first initializes PIGPIO (a GPIO control library for Raspberry Pi), then initializes I2C communication and enables the MPU6050.
`readMPU6050(uint8_t reg, uint8_t *data, int len)` This method is used to read data from the specified register of the sensor.
Finally, we got the raw acceleration and gyroscope data.
* For pressure, it connects with ADS1115 to read data. The ADS1115 is a useful device for interfacing analog sensors with digital systems, providing accurate and reliable measurements of analog signals. First initializes the ADS1115, sets the gain, and creates an analog input channel (A0). It continuously reads the raw ADC value and converts it to voltage. From the output, we intend to observe the pressure value and the voltage value.
## Signal Processcing
## Judgment Section
## Response Section
## Communication