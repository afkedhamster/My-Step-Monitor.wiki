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
* For pressure sensor, it connects with ADS1115 to read data. The ADS1115 is a useful device for interfacing analog sensors with digital systems, providing accurate and reliable measurements of analog signals. First, set up the ADS1115's configuration registers to select the channel you want to read, set the gain and data rate, etc. `ADS_measure(uint16_t mux, uint16_t pga, uint16_t dr) ` Then you can read the data from the conversion register. The method first sets the configuration register of the ADS1115, then starts a conversion, waits for the conversion to complete, and finally reads the conversion result. The conversion result is a 16-bit integer representing the voltage of the analog input.
## Signal Processcing
After obtaining raw data from sensors, we need further process the data to be more available to use.
* For MPU6050, we need convert the raw data to practical data `convertAccel(int16_t raw)` `convertGyro(int16_t raw)` These two methods are used to convert raw acceleration and gyroscope data into actual acceleration (unit: g) and angular velocity (unit: degrees/second). `return raw / 16384.0; // +-2g` `return raw / 131.0; // +-250` The raw data are 16-bit signed integers, converted by dividing by a specific value (16384 for acceleration, 131 for gyroscope).
* For pressure sensor, from the output, we intend to observe both the pressure value and the voltage value. First, check whether the read data is greater than 32768 `ret0 = ret0 > 32768 ? 0 : ret0;`. If so, set the data to 0. This is because the ADS1115 is a 16-bit analog-to-digital converter, so its data range is -32768 to 32767. Next, convert the read data into voltage `double ret_v0 = (ret0*2.048)/32768;`. This is accomplished by multiplying the data by the voltage range (2.048V) and then dividing by 32768. This will give you a floating point number representing the voltage.

After completing the above two sets of programs, we will connect the physical object with the Raspberry Pi, test the implementation of the function, and modify the code. Finally, wrap the device, simplying code structure.
## Judgment Section
## Response Section
## Communication