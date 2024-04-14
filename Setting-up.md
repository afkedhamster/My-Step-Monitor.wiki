Follow the instructions here to duplicate a My-Step-Monitor on your own RPi!
# Environment Setup
- Install CMake and PIGPIO library on you RPi by entering the following codes in Terminal:
```
// Installing CMake
sudo apt-get install cmake 

// Installing PIGPIO library
wget https://github.com/joan2937/pigpio/archive/master.zip
unzip master.zip
cd pigpio-master
make
sudo make install
```
# Source Code Downloading 
- Clone the My-Step-Monitor repository
```
git clone https://github.com/afkedhamster/My-Step-Monitor
```
# Make & Have Fun
- Change to the directory of the unzipped source code and run the following commands in Terminal:
```
sudo CMake CMakeLists.txt
sudo make

```

 