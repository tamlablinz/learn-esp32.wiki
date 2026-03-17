# Intro

This page serves as tutorial and code repository for those interested in learning how to design musical interfaces with ESP32 boards under Circuitpython. 
Looking for Arduino code? Please check my other page [here](https://github.com/ultranoise/learn-esp32/wiki/ESP32-for-Musical-Interfaces-Course) for a similar wiki with Arduino. 

# Digital Lutherie

Digital lutherie combines instrument making with embedded computation: we build objects that sense human gestures, transform them into data, and map that data to sound synthesis or control. This involves:

* Inputs: capture movement, pressure, touch, proximity.

* Processing: filtering, scaling and structuring input information.

* Mapping: communicate with synthesizers, DAWs or physical feedback.

* Synthesis: the programming and use of a sound engine


![mapping](https://github.com/ultranoise/learn-esp32/blob/master/images/mapping.png)





# Musical Interface Design with Microcontrollers

A [microcontroller](https://robocraze.com/collections/boards-microcontrollers) is a complete computer system packed onto a single, compact integrated circuit (or chip). Unlike the powerful processor in your laptop or smartphone, which is designed for a vast range of general-purpose tasks, a microcontroller is built for a specific, dedicated function. We will use them to create musical interfaces. 

![thonny's preferences](https://github.com/ultranoise/learn-esp32/blob/master/images/micro.png)

There are many varieties of Microcontrollers tailored for different applications. They are often categorized by their architecture, memory size, and processing power (e.g., 8-bit, 16-bit, or 32-bit).

![thonny's preferences](https://github.com/ultranoise/learn-esp32/blob/master/images/microcontroller.png)

To function as a self-contained computer, a microcontroller integrates several key components onto one chip: 

* Central Processing Unit (CPU): This is the core of the microcontroller. It fetches instructions from the program memory, decodes them, and executes them to perform tasks. 

* Memory: Microcontrollers have two main types of memory. Read-Only Memory (ROM) or Flash memory stores the program code that tells the microcontroller what to do. Random Access Memory (RAM) is used for temporary data storage while the program is running. 

* Input/Output (I/O) Ports: These are the pathways that allow the microcontroller to connect with the outside world. They can read data from sensors (like temperature or light sensors) and control external devices like [motors](https://robocraze.com/collections/motors-mechanical), [LEDs](https://robocraze.com/collections/leds), and [displays](https://robocraze.com/collections/displays-raspberry-pi). 

* Timers and Counters: These peripherals are crucial for tasks that require precise timing, such as creating delays, measuring frequencies, or [controlling the speed of a motor](https://robocraze.com/blogs/post/speed-control-of-dc-motor).
 
* Communication Interfaces: To talk to other devices or microcontrollers, they include protocols like UART (for simple serial communication), SPI, and I2C, which allow for more complex data exchange.

For example, a musical interface will load our program at memory and run it at the CPU. The program will read the input from sensors and communicate via MIDI with a laptop. 

The operation of a microcontroller is a continuous loop of reading and executing instructions from the program we will write. When powered on, the CPU begins by fetching the first instruction from its program memory. Microcontrollers can execute thousands or millions of times per second, allowing the it to monitor inputs and change outputs in real-time.    

# Signals

Analog signals are very important in electrical engineering and electronics. They often appear as changes in voltage and current. Continuous signals are common in nature. They show up as continuous variables such as temperature, wind speed, pressure, humidity, and pH levels.

We can differenciate among three different types of signals:

* Discrete: they are binary, they take a value "1" or "0"

* Analog: they are continuous in their range

![signals](https://github.com/ultranoise/learn-esp32/blob/master/images/signals2.jpeg)

When reading or writing signals with the microcontroller, we will connect digital signals to GPIO digital pins, and the analog to ADC or DAC analog pins. At microcontrollers, almost all pins can work as digital ins or outs. However, only a few can read or write analog signals. These are labelled as ADC or DAC. 

In the following figure you find a resume of this logic:

![in_outs](https://github.com/ultranoise/learn-esp32/blob/master/images/in_outs.png)




# Sensors

Musical interfaces usually capture performers's activity with sensors. A sensor is often defined as a device that receives and responds to a signal or stimulus. The stimulus is sensed and converted into electrical signal. For example, a light sensor will change some of its features (electrical resistance, or internal voltage) reflecting the amount of light in a range. 

There are many different types of sensors. In regard to their use with microcontrollers, we can classify them among:

## Resistive Analog Sensors: 
* Examples: examples are Light Dependant Resistors LDR, Force Sensing Resistors FSR, potentiometers, etc.
* Change their nominal resistance with the magnitude (light, force, etc).
* They usually require voltage dividers to read their values (see next section).
* We will usually connect them to ADC pins in the microcontroller.
* We will read them with analog read instructions.
* They usually have 2 legs or pins.

![thonny's preferences](https://github.com/ultranoise/learn-esp32/blob/master/images/LDR.png)
![thonny's preferences](https://github.com/ultranoise/learn-esp32/blob/master/images/FSR.png)
![thonny's preferences](https://github.com/ultranoise/learn-esp32/blob/master/images/poti.png)


## Voltage out Analog Sensors:
* Examples: microphones, infrared distance sensors, analog out accelerometers, etc.
* They usually incorporate some small circuit in the sensor
* They do not require voltage divider to read their values
* We will usually connect them to ADC pins in the microcontroller.
* We will read them with analog read instructions.
* They usually have 3 legs or pins.
![thonny's preferences](https://github.com/ultranoise/learn-esp32/blob/master/images/distance_sensor.png)
![thonny's preferences](https://github.com/ultranoise/learn-esp32/blob/master/images/ultrasound.png)
![thonny's preferences](https://github.com/ultranoise/learn-esp32/blob/master/images/thermistor.png)

## Buttons and Switches
* They only open and close the circuit at their position.
* They usually have 2 legs or pins, but often they duplicate them (often 4 or more).
* We will usually connect them to GPIO pins in the microcontroller.
* We will read them with digital read instructions. 

## Digital Out Continuous Sensors
* Examples: MPU6050 accelerometers, VLX5013 Distance Sensor, etc
* They are a digital implementation of typical analog sensors
* They usually incorporate some small circuit in the sensor
* They usually implement communication via some bus or protocol: I2C, SPI, etc

# A Typical Circuit to Connect Resistive Analog Sensors
Voltage dividers are one of the most fundamental circuits in electronics.

Microcontrollers can easily measure voltage, but they cannot measure resistance change. For this reason, for using resistive sensors it is necessary to transform resistance change into voltage change. 

For that we use a simple circuit called "voltage divider". You can build it by simply adding a resistor in series to the sensor. The point in the middle, the connection between sensor and resistor, will be connected to an ADC pin at the microcontroller. 

![thonny's preferences](https://github.com/ultranoise/learn-esp32/blob/master/images/voltage_divider.png)

# The microcontroller board: ESP32

ESP32 is a 32-bit microcontroller with integrated Wi-Fi + Bluetooth features that targets a wide range of applications. It is a series of low-power and low-cost developed by [Espressif Systems](https://en.wikipedia.org/w/index.php?title=Espressif_Systems&action=edit&redlink=1).

There is a vast catalogue of ESP32 boards with different features. It is powerful enough to run complicated routines, and sufficient memory to deal with basic signal processing. It can be used to communicate with other devices via MIDI, OSC, Bluetooth, and other protocols. Or it can be configured as a human device interface (mouse, keyboard, joystick, etc). Its low price (typically 3 - 5 euro) and availability make it ideal for learning how to design musical interfaces. 

ESP32 can be programmed with Arduino, C, circuitpython, etc. 

# Programming microcontrollers with CircuitPython

During this tutorial, CircuitPython will be our programming language. CircuitPython is a programming language designed to simplify experimenting and learning to code on low-cost microcontroller boards. It is a micro version of python, or a micropython wrap with plenty of sensor and hardware libraries already included in the main package. It helps the creative use of microcontrollers and microprocessors. 

The benefits of Circuitpython compared to other programming languages are:

* No installation needed: python runs on the board

* No compilation needed: python is interpreted, we only send commands to the board

* Easy programming: basic python is easier for newbies, the programs are at least 50% shorter in lines of code

* Easy interface: Circuitpython boards appear as a mounted disk in your computer

* Easy code retrieval: the code can be read and extracted from the board

The cons of using Circuitpython are:

* For complicated routines it is slower than C language

* It does not allow pin interruptions

If you want to know more, visit the [CircuitPython Essentials Documentation](https://learn.adafruit.com/circuitpython-essentials/circuitpython-essentials). 

The documentation of the core modules is here: https://docs.circuitpython.org/en/latest/docs/index.html

The reference of each core module can be found here: https://docs.circuitpython.org/en/latest/shared-bindings/index.html#modules

# Installing CircuitPython at new ESP32 boards

After purchasing a new board, it is necessary to install Circuitpython in the board. If you do not do that, it will simply not be detected as a Circuitpython device. You can always unsinstall Circuitpython if you prefer using other programming languages. The process of installing Circuitpython is called "flashing the board with Circuitpython". 

First time flashing? Your board needs to be enabled by pressing this combination of two buttons: 

* Press button "0" and do not release

* Press button "RST" and release

* Release button "0"

Your board will be now enabled to be flashed with Circuit Python. 


If reflashing Circuit Python is needed open this page preferably with Chrome: https://circuitpython.org/downloads and look for your board (usually https://circuitpython.org/board/lolin_s2_mini/ or ). In the following sections links to particular boards we use are provided. 

* connect USB-C cable to the COM port of the ESP32-S3 or S2

* Run the installer from the website clicking on "Open Installer"

* In the first pop-up window, click on Connect and select your Serial Port (I selected the wchusb version)

* Click Next and the process of erasing and flashing the board will begin. The installer first creates a boot drive called S3DKC1BOOT (or S2MINI or similar) but it can only be accessed when the USB cable is at the USB Port labelled "USB" (not at COM). When the installer asks for the S3DKC1BOOT Drive (or S2MINIBOOT) disconnect the cable to the USB Port or just unplug and plug it again, wait a few seconds, and the drive will appear in your Finder or Windows browser. Select it.

* The installer will install the adafruit libraries and will rename the boot drive as CIRCUITPY. Please select it when a pop-up window requires it.

*Add the WIFI details if wanted and check if the board can be accessed with Thonny.

*If you are flashing many boards, the webpage sometimes needs to be reloaded to find the serial port.

**Nothing worked?** Try a manual installation from the terminal following these instructions:

Download the firmware binary file from [circirtpython.org](https://circuitpython.org/board/seeed_xiao_esp32c3/) After downloading the correct bin file, navigate to the folder, and open a cmd terminal there.

```pip install esptool``` (if not already installed)

```ls /dev/cu*``` (check port in MacOS)

```ls /dev/ttyS* /dev/ttyUSB*``` (check port in Linux)

```mode``` (check port in Windows)

```esptool.py --chip esp32s2 --port /dev/cu.usbmodem11301 erase_flash``` (erase flash)

```esptool.py --chip esp32s3 --port /dev/cu.usbmodem11301 --baud 460800 write_flash -z 0x0 adafruit-circuitpython-lolin_esp32s3-en_GB-9.1.1.bin``` (erase flash, use your port name and bin file)




# IDE (Programming Environment) Installation

An IDE is the software to program and debug your programs. We will use the open source IDE Thonny. Install Thonny for your platform: [download](https://thonny.org/)

To test it, connect the board to the USB labelled port (not COM) and check:

- you see a new mass storage folder called "CIRCUITPY" at your files browser

- Download [this ZIP file](https://github.com/tamlablinz/learn-esp32/blob/master/images/mylib.zip), extract it and copy its contents (and not the zip file) to the folder /CIRCUITPY/lib in the ESP32.

- at Thonny's preferences interpreter you see the ESP32 port. Also select "CircuitPython (generic)" as your interpreter. 

![thonny's preferences](https://github.com/ultranoise/learn-esp32/blob/master/images/thonny1.png)


# Board Parts Description

Each board will have different features but they all have pins we have to configure and use. These pins can be:

* GPIO: Total Multifunctional pins for digital input/output devices. 

* ADC: 16-bit Analog to Digital Converter pins (to connect analog sensors). 

* DAC: 8-bit Digital to Analog pins to produce digital signals into analog voltage signal outputs (use it with audio, motors, and LEDs).

* TOUCH Pad: capacitive sensing Gpins, that detect physical touch by the human body. This technique can replace mechanical buttons and switches to eliminate mechanical wear and tear.

* PWM: they can be used for dimming LEDs or controlling motors etc.

* I2C and SPI: the I2C and SPI Bus can serve to communicate with digital devices (for example, complex digital sensors and displays)

* UART: provide asynchronous communication and support to RS232, RS485, and IrDA too.


# Boards used in the class

At my workshops we often use one of the following ESP32 boards:

1) a ESP32-S3 WROOM-1 N8R2 with two USB-C ports. It has Wi-Fi + Bluetooth LE, 2 MB PSRAM and 8 MB SPI Flash.

2) a ESP32-S2 WROOM with one microUSB port

3) a ESP32-S2 with USB-C port 

### ESP32-S3 N8R2

It is similar to the original Espressif ESP32-S3-DevKit-1

![ESP32-S3](https://ae01.alicdn.com/kf/Sbc5b2bf0ef764315aaf5eeed266e6cc1G.jpg)

Pinout (although this is a different board, their pinouts are the same):

![ESP32-S3 pinout](https://github.com/tamlablinz/learn-esp32/blob/master/images/ESP32-S3-DevKitC-1-Pin-Layout.png)


RGB LED | Addressable RGB LED, driven by GPIO48.
-- | --
USB Port | ESP32-S3 full-speed USB OTG interface, compliant with the USB 1.1  specification. The interface is used for power supply to the board, for  flashing applications to the chip, for communication with the chip  using USB 1.1 protocols, as well as for JTAG debugging.


**Reflashing this ESP32-S3**

If reflashing is needed (only admin) open this page with chrome: https://circuitpython.org/board/espressif_esp32s3_devkitc_1_n8r2/


### ESP32-S2 MINI (WEMOS, LOLIN, HEILEGE, etc)

![](https://iothook.com/wp-content/uploads/2025/02/ESP32-S2FN4R2-S2-Mini-Pinout.jpeg)

![](https://www.wemos.cc/en/latest/_images/s2_mini_v1.0.0_1_16x161.jpg)

![](https://www.studiopieters.nl/wp-content/uploads/2022/08/WEMOS-ESP32-S2-MINI.png)

ESP32-S2FN4R2 WiFi SoC, 4 MB Flash (embedded) and 2 MB PSRAM (embedded)

Circut Python installation: https://circuitpython.org/board/lolin_s2_mini/

### ESP32-S2

![ESP32- S2 board by Olimex](https://www.olimex.com/Products/IoT/ESP32-S2/ESP32-S2-DevKit-Lipo-USB/images/ESP32-S2-DevKitLipo-USB-b.jpg)

![ESP32-S2 pinout](https://www.olimex.com/Products/IoT/ESP32-S2/ESP32-S2-DevKit-Lipo-USB/resources/ESP32-S2-DevKitLiPo-GPIO.png)

Circuit Python Install with [https://circuitpython.org/board/lilygo_ttgo_t8_esp32_s2_wroom/](https://circuitpython.org/board/lilygo_ttgo_t8_esp32_s2_wroom/)

RGB LED: board.IO18

# Particular Pins (often do not use)

**Do Not Use (generally)**

    gpio.43 Used for USB/Serial U0TXD
    gpio.44 Used for USB Serial U0RXD
    gpio.19 Used for native USB D-
    gpio.20 Used for native USB D+

**Strapping Pins**

Typically these can be used, but you need to make sure they are not in the wrong state during boot.

    gpio.0 Boot Mode. Weak pullup during reset. (Boot Mode 0=Boot from Flash, 1=Download)
    gpio.3 JTAG Mode. Weak pull down during reset. (JTAG Config)
    gpio.45 SPI voltage. Weak pull down during reset. (SPI Voltage 0=3.3v 1=1.8v)
    gpio.46 Boot mode. Weak pull down during reset. (Enabling/Disabling ROM Messages Print During Booting)

# Important Configuration Files (boot.py and code.py)

* ```code.py``` (or main.py) is directly run on startup after every new start.

* ```boot.py``` (if it exists) runs only once on startup before workflows are initialized (that means before code.py). This lays the ground work for configuring USB at startup rather than it being fixed. It is necessary to configure the board for using MIDI (see MIDI section below).


# Installing additional Circuitpython Libraries

Circuitypthon provides core libraries for reading common functions like configuring pins, reading ADCs, writing DACs, etc. For using  particular sensor models, displays, communication protocols (MIDI, Bluetooth, OSC, DMX, etc) it is necessary to install other libraries. 

Installing a library only means copying a .py or .mpy to the /lib folder of your board. 

Libraries can be downloaded in bundles from https://circuitpython.org/libraries . You just have to find the fie with the name according to your sensor, and copy the .mpy files to the /lib folder in the mass storage folder CIRCUITPY. There is an official libraries bundle created by Adafruit for each version of Circuitpython. Additionally, there is a community bundle created ny other developers for using particular devices not directly supported by Adafruit. 

You can also read a tutorial about libraries in circuit python: https://learn.adafruit.com/adafruit-pyportal/circuitpython-libraries

# Pure Data Examples

A few pure data examples to practice mapping can be downloaded from here: https://github.com/tamlablinz/learn-esp32/tree/master/pd-patches

If you need to install Pure Data: https://puredata.info/downloads/pure-data


# Code

Where possible, each code snippet is followed by a short explanation about the circuit or technique used. 

## Functions documentation

Again, the documentation of the core modules is here: https://docs.circuitpython.org/en/latest/docs/index.html

The reference for each core module can be found here: https://docs.circuitpython.org/en/latest/shared-bindings/index.html#modules

## Specifics for ESP32 

There are plenty specificities of Circuit Python for ESP32. Take a look: https://learn.adafruit.com/circuitpython-with-esp32-quick-start/

## Discover the name of your pins and your available modules

This is how you will call them in CircuitPython
```
import board
dir(board)
```

The pin names available through ```board``` are not the same as the pins labelled on the microcontroller itself. The board pin names are aliases to the microcontroller pin names. If you look at the datasheet of your microcontroller, you'll likely find a pinout with a series of pin names, such as "PA18" or "GPIO5". If you want to get to the actual microcontroller pin name in CircuitPython:

```
import microcontroller
dir(microcontroller.pin)
```

Finally, get the list of available modules:
```
help("modules")
```

## Blinking LED (S2-Mini board)

Switch onboard LED (pin 15) on and off. 

```
import time
import board
from digitalio import DigitalInOut, Direction

led = DigitalInOut(board.IO15)    #reference to pin GPIO15 in S2 mini
led.direction = Direction.OUTPUT  #use it as output

while True:
    led.value = True   #on
    time.sleep(1.5)	
    led.value = False  #off
    time.sleep(1.5)
```

## Blinking RGB LED (only S3 board)

Switch onboard LED (pin 48) on and off. The RGB LED is accessible on pin 48, and it is programmable through the neopixel library. 
More info about neopixel usage can be found [here](https://docs.circuitpython.org/projects/neopixel/en/latest/index.html).

```
import board
import neopixel
import time
from rainbowio import colorwheel

#print(board.NEOPIXEL)

led = neopixel.NeoPixel(board.NEOPIXEL, 1)  # for S3 boards
#led = neopixel.NeoPixel(board.IO18, 1) # for S2 boards only

led.brightness = 0.3

while True:
    led[0] = (255, 0, 0)
    time.sleep(0.5)
    led[0] = (0, 255, 0)
    time.sleep(0.5)
    led[0] = (0, 0, 255)
    time.sleep(0.5)

```


## Capacitive Touch

Read and detect capacitive touch on one pin (here IO4)

```
# SPDX-FileCopyrightText: 2018 Kattni Rembor for Adafruit Industries
#
# SPDX-License-Identifier: MIT

#CircuitPython Essentials Capacitive Touch example
import time
import board
import touchio

touch_pad = board.IO4

touch = touchio.TouchIn(touch_pad)
touch.threshold = 20000

while True:
    print(touch.raw_value)
    if touch.value:
        print("Touched!")
        
    time.sleep(0.05)
```
![thonny's preferences](https://github.com/ultranoise/learn-esp32/blob/master/images/Capacitive.jpg)

 Capacitive touch pads are central to many digital lutherie projects: they enable touch plates, sliders and performative surfaces with no moving parts.
Physical principle

Any conductor and its environment form a capacitor. The ESP32’s touch pins measure how long it takes to charge and discharge this small capacitance. When a finger approaches, the capacitance increases and the charge time changes, so the internal hardware reports a different raw value. 

* touch.raw_value gives an integer baseline that depends on pad area, wiring and environment.
* touch.value compares this to threshold for a simple True/False.


## Analog Input test
Connect a potentiometer to IO14. 
```
import time
import board
from analogio import AnalogIn

analog_in = AnalogIn(board.IO14)

def get_voltage(pin):
    return (pin.value * 3.3) / 65536  # max voltage and digital value

while True:
    print((analog_in.value,get_voltage(analog_in)))
    time.sleep(0.1)
```

## Connecting Buttons

```
import time
import board
import digitalio

#buttons definition
button1 = digitalio.DigitalInOut(board.IO13)
button1.switch_to_input(pull=digitalio.Pull.UP)

while True:
    print(button1.value)
    time.sleep(0.1)
```

## Connect to Wifi

```
import ipaddress
import wifi

ssid="xxxxx"
passwd="xxxxxxx"

print('Hello World!')

for network in wifi.radio.start_scanning_networks():
    print(network, network.ssid, network.channel)
wifi.radio.stop_scanning_networks()

print("joining network...")
print(wifi.radio.connect(ssid=ssid,password=passwd))
# the above gives "ConnectionError: Unknown failure" if ssid/passwd is wrong

print("my IP addr:", wifi.radio.ipv4_address)
```

## Create Access Point

More info on the ```wifi``` module: https://docs.circuitpython.org/en/latest/shared-bindings/wifi/index.html# or https://learn.adafruit.com/pico-w-wifi-with-circuitpython/pico-w-basic-wifi-test

```
# import wifi module
import wifi

# set access point credentials
ap_ssid = "myAP"
ap_password = "password123"

# You may also need to enable the wifi radio with wifi.radio.enabled(true)

# configure access point
wifi.radio.start_ap(ssid=ap_ssid, password=ap_password)

"""
start_ap arguments include: ssid, password, channel, authmode, and max_connections
"""

# print access point settings
print("Access point created with SSID: {}, password: {}".format(ap_ssid, ap_password))

# print IP address
print("My IP address is", wifi.radio.ipv4_address)

```

## OSC communication as access point

Microosc for Circuitpython is a minimal implementation for sending and receiving only floats, integers and strings. More info: https://circuitpython-microosc.readthedocs.io/en/latest/

Find the library at the /src folder of this repository. 

Example for sending one float

```
# import wifi module
import wifi
import time
import os
import socketpool
import microosc
import board
import touchio

# set access point credentials
ap_ssid = "myAP2"
ap_password = "password123"

# configure access point
wifi.radio.start_ap(ssid=ap_ssid, password=ap_password)

# print IP address
print("AP active: ", wifi.radio.ap_active)
print("Access point IP: ", wifi.radio.ipv4_address_ap) # esp32: 192.168.4.1

#Configure OSC
socket_pool = socketpool.SocketPool(wifi.radio)
osc_client = microosc.OSCClient(socket_pool, "192.168.4.2", 5000) # connected laptop: 192.168.4.2
msg = microosc.OscMsg( "/capacitive", [0,], ("f",) )

#capacitive touch pin definition
touch_pad = board.IO4
touch = touchio.TouchIn(touch_pad)
touch.threshold = 20000


while True:
    try:
        msg.args[0] = touch.raw_value
        osc_client.send(msg)
        time.sleep(0.1)

    except Exception as e:  #in case there is no client connected
        print("Error: (no client connected)", e)
        time.sleep(0.1)


```

Example for two floats, or other types

```
# import wifi module
import wifi
import time
import os
import socketpool
import microosc
import board
import touchio

# set access point credentials
ap_ssid = "kike_AP"
ap_password = "password123"

# configure access point
wifi.radio.start_ap(ssid=ap_ssid, password=ap_password)

# print IP address
print("AP active: ", wifi.radio.ap_active)
print("Access point IP: ", wifi.radio.ipv4_address_ap) # esp32: 192.168.4.1

#Configure OSC
socket_pool = socketpool.SocketPool(wifi.radio)
osc_client = microosc.OSCClient(socket_pool, "192.168.4.2", 5000) # connected laptop: 192.168.4.2

#define the message length and type, here two floats
msg = microosc.OscMsg( "/capacitive", [0.99, 0.3, ], ("f", "f", ) )

# send two ints
# msg = microosc.OscMsg("/1/xy1", [3, 3], ("i", "i")) # fmt-skip
# send int and string
# msg = microosc.OscMsg("/1/message", [123, "hello there"], ("i", "s")) # fmt-skip

#capacitive touch pin definition for two pins
touch_pad = board.IO4
touch = touchio.TouchIn(touch_pad)
touch_pad2 = board.IO5
touch2 = touchio.TouchIn(touch_pad2)


while True:
    try:
        msg.args[0] = touch.raw_value
        msg.args[1] = touch2.raw_value
        osc_client.send(msg)
        time.sleep(0.1)

    except Exception as e:  #in case there is no client connected
        print("Error: (no client connected)", e)
        time.sleep(1)







```





## OSC communication with external router

OSC requires the library ```microosc``` (https://circuitpython-microosc.readthedocs.io/en/latest/), which can be downloaded with the Circuit Python community bundle (https://circuitpython.org/libraries). We have also included it into our particular lib.zip bundle. 

```
"""send capacitive touch value with OSC, assumes native `wifi` support"""

import time
import os
import wifi
import socketpool

import microosc

import board
import touchio


#capacitive touch pin definition
touch_pad = board.IO4
touch = touchio.TouchIn(touch_pad)
touch.threshold = 20000

#Connect to the network
wifi.radio.connect("xxxxx","xxxxxxxx")
print("my ip address:", wifi.radio.ipv4_address)

socket_pool = socketpool.SocketPool(wifi.radio)
osc_client = microosc.OSCClient(socket_pool, "192.168.1.34", 5000)

#message definition
msg = microosc.OscMsg( "/capacitive", [0,], ("f",) ) 
#msg = microosc.OscMsg( "/capacitive", [0.99, 3, ], ("f", "i", ) ) #for more


while True:
   
    msg.args[0] = touch.raw_value
    osc_client.send(msg)
    time.sleep(0.1)
    
```

## MIDI Communication

ESP S2 and S3 models provide USB Host capabilities. Therefore it is possible to implement the USB MIDI protocol (https://docs.circuitpython.org/en/latest/shared-bindings/usb_midi/index.html). For using USB MIDI in Circuitpython you need to install the adafruit_midi library. 

The general information about circuit python and USB can be found here: https://learn.adafruit.com/customizing-usb-devices-in-circuitpython/circuitpy-midi-serial

An important detail with USB MIDI is that it is only possible to configure USB devices in the boot.py file. If you try to configure or change the USB device after boot.py you will get an error. For this reason, it is mandatory to have a boot.py file (create this file if necessary) with the following:

```
import usb_midi
import usb_hid

usb_hid.disable()
usb_midi.enable()
```

Everytime you change the boot.py it is necessary to hard reset the board by presing RST button. 


## MIDI: sensor value to Control Change

Once you have the boot.py file as it is explained in the previous section, you can create another .py file with:

```
# SPDX-FileCopyrightText: 2021 ladyada for Adafruit Industries
# SPDX-License-Identifier: MIT
# simple_test
# modified by enrique tomas

import time
import random
import usb_midi
import board
import touchio
import adafruit_midi
from adafruit_midi.control_change import ControlChange


#set MIDI ports
print(usb_midi.ports)
midi = adafruit_midi.MIDI(
    midi_in=usb_midi.ports[0], in_channel=0, midi_out=usb_midi.ports[1], out_channel=0
)


# Prepare capacitive touch input
touch_pad = board.IO4
touch = touchio.TouchIn(touch_pad)

while True:
    # note how a list of messages can be used
    print(int(touch.raw_value/512))
    midi.send(ControlChange(3,int(touch.raw_value/512))) #65536 ->128
    time.sleep(0.1)
```

## MIDI Capacitive Value with Calibration Routine

```
# SPDX-FileCopyrightText: 2021 ladyada for Adafruit Industries
# SPDX-License-Identifier: MIT
# simple_test
# modified by enrique tomas

import time
import random
import usb_midi
import board
import touchio

import adafruit_midi
from adafruit_midi.control_change import ControlChange


#set MIDI ports
print(usb_midi.ports)
midi = adafruit_midi.MIDI(
    midi_in=usb_midi.ports[0], in_channel=0, midi_out=usb_midi.ports[1], out_channel=0
)

# Prepare capacitive touch input
touch_pad = board.IO4
touch = touchio.TouchIn(touch_pad)



# Phase de calibration
print("Calibration : touch the pad during 5 seconds.")
min_raw = 65535
max_raw = 0

start_time = time.monotonic()
calibration_duration = 5  # durée en secondes

# Fonction pour normaliser les données
def get_normalized_value(touch):
    raw_value = touch.raw_value
    print("raw value ",raw_value)
    constrained_value = max(min_raw, min(raw_value, max_raw))
    print("normalized value ",int((constrained_value - min_raw) * 127 / (max_raw - min_raw)))
    return int((constrained_value - min_raw) * 127 / (max_raw - min_raw))

while time.monotonic() - start_time < calibration_duration:
    raw_value = touch.raw_value
    min_raw = min(min_raw, raw_value)
    max_raw = max(max_raw, raw_value)
    print(f"Calibration running... Min: {min_raw}, Max: {max_raw}")
    time.sleep(0.1)

print(f"Calibration finished. Min: {min_raw}, Max: {max_raw}")


while True:

    touch1_value = get_normalized_value(touch)
       
    print("value1", int(touch1_value/512))
    midi.send(ControlChange(3,int(touch1_value))) #65536 ->128
    time.sleep(0.1)

```

## MIDI Analog In & Capacitive Toch Calibration

```
# SPDX-FileCopyrightText: 2021 ladyada for Adafruit Industries
# SPDX-License-Identifier: MIT
# simple_test
# modified by enrique tomas

import time
import random
import usb_midi
import board
import touchio

import adafruit_midi
from adafruit_midi.control_change import ControlChange

from analogio import AnalogIn


#set MIDI ports
print(usb_midi.ports)
midi = adafruit_midi.MIDI(
    midi_in=usb_midi.ports[0], in_channel=0, midi_out=usb_midi.ports[1], out_channel=0
)

# Prepare capacitive touch input
touch_pad = board.IO4
touch = touchio.TouchIn(touch_pad)

#Prepara analog input
analog = AnalogIn(board.IO14)

# Phase de calibration
print("Calibration : touch the pad during 5 seconds.")
min_raw_touch = 65535
max_raw_touch = 0
min_raw_analog = 65535
max_raw_analog = 0



# Function for getting and normalizing capacitive input value
def get_normalized_value_touch(touch):
    raw_value = touch.raw_value
    print("raw value ",raw_value)
    constrained_value = max(min_raw_touch, min(raw_value,max_raw_touch))
    print("normalized value ",int((constrained_value - min_raw_touch) * 127 / (max_raw_touch - min_raw_touch)))
    return int((constrained_value - min_raw_touch) * 127 / (max_raw_touch - min_raw_touch))

# Function for getting and normalizing analog input value
def get_normalized_value_analogIn(analog):
    raw_value = analog.value
    print("raw value ",raw_value)
    constrained_value = max(min_raw_analog, min(raw_value, max_raw_analog))
    print("normalized value ",int((constrained_value - min_raw_analog) * 127 / (max_raw_analog - min_raw_analog)))
    return int((constrained_value - min_raw_analog) * 127 / (max_raw_analog - min_raw_analog))

start_time_touch = time.monotonic()
calibration_duration = 5  # durée en secondes

#calibration period for capacitive touch at the beginning of the program
while time.monotonic() - start_time_touch < calibration_duration:
    raw_value = touch.raw_value
    min_raw_touch = min(min_raw_touch, raw_value)
    max_raw_touch = max(max_raw_touch, raw_value)
    print(f"Calibration running... Min: {min_raw_touch}, Max: {max_raw_touch}")
    time.sleep(0.1)

print(f"Touch Calibration finished. Min: {min_raw_touch}, Max: {max_raw_touch}")

start_time_analog = time.monotonic()
#calibration period for analog input at the beginning of the program
while time.monotonic() - start_time_analog < calibration_duration:
    raw_value = analog.value
    min_raw_analog = min(min_raw_analog, raw_value)
    max_raw_analog = max(max_raw_analog, raw_value)
    print(f"Calibration running... Min: {min_raw_analog}, Max: {max_raw_analog}")
    time.sleep(0.1)

print(f"Analog Calibration finished. Min: {min_raw_analog}, Max: {max_raw_analog}")


while True:

    touch1_value = get_normalized_value_touch(touch)
    analog1_value = get_normalized_value_analogIn(analog)
       
    print("touch1_value", int(touch1_value))
    midi.send(ControlChange(3,int(touch1_value))) #65536 ->128
    
    print("analog1_value", int(analog1_value))
    midi.send(ControlChange(3,int(touch1_value))) #65536 ->128
    
    time.sleep(0.1)


```


## MIDI note on/off test

(do not forget the boot.py file)
```
# SPDX-FileCopyrightText: 2021 ladyada for Adafruit Industries
# SPDX-License-Identifier: MIT
# simple_test
# modified by enrique tomas

import time
import random
import usb_midi

import adafruit_midi
from adafruit_midi.control_change import ControlChange
from adafruit_midi.note_off import NoteOff
from adafruit_midi.note_on import NoteOn

#set MIDI ports
print(usb_midi.ports)
midi = adafruit_midi.MIDI(
    midi_in=usb_midi.ports[0], in_channel=0, midi_out=usb_midi.ports[1], out_channel=0
)
print("Midi test: send a note on/off")

# Convert channel numbers at the presentation layer to the ones musicians use
print("Default output channel:", midi.out_channel + 1)
print("Listening on input channel:", midi.in_channel + 1)

while True:
    midi.send(NoteOn(44, 120))  # G sharp 2nd octave
    time.sleep(0.5)
    # note how a list of messages can be used
    midi.send(NoteOff("G#2", 120))
    time.sleep(0.5)

```

More information about usb_midi can be found [here](https://docs.circuitpython.org/en/latest/shared-bindings/usb_midi/index.html).
More information about adafruit_midi can be found [here](https://docs.circuitpython.org/projects/midi/en/latest/api.html). 

## Exercise 1: Program a monophonic midi instrument which triggers a random MIDI note after touching a pin

```


```

## Play in loop MIDI notes from a list

```
# SPDX-FileCopyrightText: 2021 ladyada for Adafruit Industries
# SPDX-License-Identifier: MIT
# simple_test
# modified by enrique tomas

import time
import random
import usb_midi

import adafruit_midi
from adafruit_midi.control_change import ControlChange
from adafruit_midi.note_off import NoteOff
from adafruit_midi.note_on import NoteOn

#set MIDI ports
print(usb_midi.ports)
midi = adafruit_midi.MIDI(
    midi_in=usb_midi.ports[0], in_channel=0, midi_out=usb_midi.ports[1], out_channel=0
)
print("Midi test: send a note on/off")

# Convert channel numbers at the presentation layer to the ones musicians use
print("Default output channel:", midi.out_channel + 1)
print("Listening on input channel:", midi.in_channel + 1)

notes_list = [60, 62, 63, 65, 67, 68, 70] #a scale 

i = 0 #index to read the list
while True:
    midi.send(NoteOn(notes_list[i], 120))  # G sharp 2nd octave
    time.sleep(0.5)
    # note how a list of messages can be used
    midi.send(NoteOff(notes_list[i], 120))
    time.sleep(0.5)
    i = (i + 1) % 7  # run from 0 to 6
    print(i)
```


## MIDI Control Change with Capacitive Touch

```
# SPDX-FileCopyrightText: 2021 ladyada for Adafruit Industries
# SPDX-License-Identifier: MIT
# simple_test
# modified by enrique tomas

import time
import random
import usb_midi

import board
import touchio

import adafruit_midi
from adafruit_midi.control_change import ControlChange
from adafruit_midi.note_off import NoteOff
from adafruit_midi.note_on import NoteOn

#set MIDI ports
print(usb_midi.ports)
midi = adafruit_midi.MIDI(
    midi_in=usb_midi.ports[0], in_channel=0, midi_out=usb_midi.ports[1], out_channel=0
)
print("Midi test: send a note on/off")

# Convert channel numbers at the presentation layer to the ones musicians use
print("Default output channel:", midi.out_channel + 1)
print("Listening on input channel:", midi.in_channel + 1)

# Prepare capacitive touch input
touch_pad = board.IO4
touch = touchio.TouchIn(touch_pad)

while True:
    # note how a list of messages can be used
    print(int(touch.raw_value/512))
    midi.send(ControlChange(3,int(touch.raw_value/512))) #65536 ->128
    time.sleep(0.05)

```

## Averaged time of typical functions

We can estimate the time your  microcontroller spends at a function  running it several times, in this case 10000 times. 

```
import time
import board
import touchio
from analogio import AnalogIn
import digitalio
import usb_midi
import adafruit_midi
from adafruit_midi.control_change import ControlChange
from adafruit_midi.note_on import NoteOn


#set MIDI ports
print(usb_midi.ports)
midi = adafruit_midi.MIDI(
    midi_in=usb_midi.ports[0], in_channel=0, midi_out=usb_midi.ports[1], out_channel=0
)

#imputs definitions
button1 = digitalio.DigitalInOut(board.IO13)
button1.switch_to_input(pull=digitalio.Pull.UP)
analog_in = AnalogIn(board.IO14)
touch_pad = board.IO4
touch = touchio.TouchIn(touch_pad)

#loop counter
i=0

print("computing operation 10000 times.")

#init time
start = time.monotonic_ns()

while i < 10000:                       # averaged elapsed time (excluding 5us of counter i+1)
    button1.value                      # ~3usec
    #touch.raw_value                   # ~7usec
    #analog_in.value                   # ~205usec
    #time.sleep(0.001)                 # ~990usec
    #midi.send(ControlChange(3,100))   # ~675usec
    #midi.send(NoteOn(44, 120))        # ~717usec
    i = i + 1                          # ~5usec


end = time.monotonic_ns()

print("Averaged Time of operation (us):", (end - start)/ 1_000_000/10)  
```


## Non-blocking Blinking LED

```
#For S2-mini boards

import time
import board
from digitalio import DigitalInOut, Direction

led = DigitalInOut(board.IO15)    #reference to pin GPIO15 in S2 mini
led.direction = Direction.OUTPUT  #use it as output

BLINK_DURATION = 0.5
LAST_BLINK_TIME = time.monotonic()
led_value=0

while True:
    now = time.monotonic()
    
    if now >= LAST_BLINK_TIME + BLINK_DURATION:
        led.value = not led.value
        LAST_BLINK_TIME = time.monotonic()
```
```
# For S3 boards
# SPDX-FileCopyrightText: 2020 FoamyGuy for Adafruit Industries
#
# SPDX-License-Identifier: MIT
# modified by enrique tomas

"""
Using time.monotonic() to blink the built-in LED.
"""
import time
import digitalio
import board
import neopixel
import time
import digitalio
import board
import neopixel

led = neopixel.NeoPixel(board.NEOPIXEL, 1)
led.brightness = 0.2

BLINK_DURATION = 0.5
LAST_BLINK_TIME = -1
led_value=0

while True:
    
    now = time.monotonic()
    
    if now >= LAST_BLINK_TIME + BLINK_DURATION:
        led_value ^= 1  # XOR with 1 alternates between 0 and 1
        led[0] = (led_value*255, 0, 0)
        LAST_BLINK_TIME = time.monotonic()

```

## Non-blocking MIDI player

```
# SPDX-FileCopyrightText: 2023 enrique tomas for Tamlab
#
# SPDX-License-Identifier: MIT


import time
import usb_midi

import adafruit_midi
from adafruit_midi.note_off import NoteOff
from adafruit_midi.note_on import NoteOn

# Durations
NOTE_ON_DURATION = 1.5
NOTE_OFF_DURATION = 1.5

# MIDI setup
print(usb_midi.ports)
midi = adafruit_midi.MIDI(
    midi_in=usb_midi.ports[0], in_channel=0,
    midi_out=usb_midi.ports[1], out_channel=0
)

note = 44
velocity = 120

playing = False

# at the beginning trigger immediately;
# or set to +NOTE_OFF_DURATION if you want a delay
next_event_time = time.monotonic()   

while True:
    now = time.monotonic()

    if now >= next_event_time:
        if playing:
            midi.send(NoteOff(note, 0))  # velocity is often ignored for Note Off; 0 is common
            print("MIDI Note Off")
            playing = False
            next_event_time = now + NOTE_OFF_DURATION
        else:
            midi.send(NoteOn(note, velocity))
            print("MIDI Note On")
            playing = True
            next_event_time = now + NOTE_ON_DURATION

    # Optionally handle incoming MIDI without blocking
    # msg = midi.receive()
    # if msg:
    #     print("Received:", msg)


```

## Exercise 2: Play a list of MIDI notes in loop using the non-blocking method and modify their pitch with capacitive touch

```
import time
import usb_midi
import board
import touchio

import adafruit_midi
from adafruit_midi.control_change import ControlChange
from adafruit_midi.note_off import NoteOff
from adafruit_midi.note_on import NoteOn


#set MIDI ports
print(usb_midi.ports)
midi = adafruit_midi.MIDI(
    midi_in=usb_midi.ports[0], in_channel=0, midi_out=usb_midi.ports[1], out_channel=0
)

#For the Capacitive Touch
touch_pad = board.IO4
touch = touchio.TouchIn(touch_pad)

# How long we want the note to stay on
NOTE_ON_DURATION = 0.5
# Variable to store when we last played the last note
LAST_NOTE_TIME = -1


notes_list = [60, 62, 63, 65, 67, 68, 70] #a scale 
i = 0 #index to read the list

playing = False
bias_touch = 0
note = 0

while True:
    # Store the current time to refer to later.
    now = time.monotonic()
    #Send the CC value for touch at pin 4 always
    midi.send(ControlChange(4,int(touch.raw_value/512))) #65536 ->128
    
    bias_touch = int(touch.raw_value/2048)
    if(bias_touch > 50):
        bias_touch = 50
        
    if not playing:
        note = notes_list[i] + bias_touch
        midi.send(NoteOn(note, 120))
        print("on")
        LAST_NOTE_TIME = now
        playing = True
        print(i)
    if playing:
        # Is it time to turn off?
        if now > LAST_NOTE_TIME + NOTE_ON_DURATION:
            midi.send(NoteOff(note, 120))
            print("off")
            playing = False
            LAST_NOTE_TIME = now
            i = (i + 1) % 7  # run from 0 to 6

```

## Assignment: 

Program a NON-BLOCKING 16 step sequencer with three analog controllable inputs (potentiometers, capacitive touch, LDR, etc): tempo, timbre and volume AND use the LED as indicator of the rate: sync blink to tempo per step. Add two buttons to start and stop the sequencer. By default the sequencer should not play at startup. 

If possible -> explore more possibilities: arpegios, modulations, chords, etc. Add more and more controls.... an enclosure etc :)


## Piezo Sensor Trigger with FFT

Connect a Piezo disc to your Analog Input and GND, using a 1 MOhm resistor between both pins. 

```
import array
import board
from analogio import AnalogIn
import neopixel
import time
from ulab import numpy as np

#led 
led = neopixel.NeoPixel(board.IO18, 1) # for S2 boards only
#led = neopixel.NeoPixel(board.NEOPIXEL, 1)  # for S3 boards
led.brightness = 0.3

analog_in = AnalogIn(board.IO17) #piezo pin

fft_size = 8
#array for the piezo readings
samples_bit = array.array('H', [0] * (fft_size+3))

print("begin_________________")
# Main Loop
while True:
    #read the piezo
    for x in range(fft_size):
        samples_bit[x] = analog_in.value
            
    #put readings in numpy array and calculate FFT   
    samples = np.array(samples_bit[3:])
    real,b = np.fft.fft(samples)    
    print(real)  #print fft real part
    
    if real[0] > 5000.0 : #check over a threshold the first partial
        led[0] = (255, 0, 0)
        print("ON___________________________")
    else:
        led[0] = (0, 0, 0)
        
    # to see elapsed time
    print("time ", time.monotonic_ns())

```

## Bluetooth MIDI

Quite easy using adafruit_ble, adafruit_midi anda dafruit_ble_midi libraries available at the libraries bundle (install them)

How to use in your computer:

MacOS:

I have tested it in MacOS and it works flawlessly. You will not discover the Bluetooth device at the Bluetooth System Settings. You have to do it at "Audio and MIDI Setup". First configure the midi device at "Audio & Midi Setup" > click on the Bluetooth icon on the upper bar > connect to the esp32 midi device. It will directly appear as another midi device in your system. Go to the same place to disconnect or every time you need to connect.

Windows:

It seems is necessary to use additional software to route bluetooth midi to our favourite audio software. In particular it is necessary to use Midiberry (https://www.microsoft.com/de-at/p/midiberry/9n39720h2m05?rtc=1&activetab=pivot:overviewtab) to get Midi Bluetooth which is able to deliver these data to another MIDI port. For this reason it is necessary to use a virtual MIDI server (like loopMidi http://www.tobias-erichsen.de/software/loopmidi.html) which finally will communicate to the audio software. The idea would be ESP32 > Midiberry > Loopback > Live Ableton. You can follow this tutorial: http://newbodyfresher.linclip.com/how-to-use-with-daw

For MIDI out:

```
# SPDX-FileCopyrightText: 2021 ladyada for Adafruit Industries
# SPDX-License-Identifier: MIT

"""
This example sends MIDI out. It sends NoteOn and then NoteOff with a random pitch bend.
"""

import time
import random
import adafruit_ble
from adafruit_ble.advertising.standard import ProvideServicesAdvertisement
import adafruit_midi
from adafruit_midi.control_change import ControlChange
from adafruit_midi.note_off import NoteOff
from adafruit_midi.note_on import NoteOn
from adafruit_midi.pitch_bend import PitchBend
import adafruit_ble_midi

# Use default HID descriptor
midi_service = adafruit_ble_midi.MIDIService()
advertisement = ProvideServicesAdvertisement(midi_service)
advertisement.appearance = 961

ble = adafruit_ble.BLERadio()
if ble.connected:
    for c in ble.connections:
        c.disconnect()

midi = adafruit_midi.MIDI(midi_out=midi_service, out_channel=0)

print("advertising")
ble.start_advertising(advertisement)

while True:
    print("Waiting for connection")
    while not ble.connected:
        pass
    print("Connected")
    # Sleep briefly so client can get ready and send setup
    # writes to the MIDIService. 0.5secs was insufficient.
    time.sleep(1.0)
    # Send one unique NoteOn/Off at the beginning to check that the
    # delay is sufficient.
    midi.send(NoteOn(20, 99))
    midi.send(NoteOff(20, 99))
    while ble.connected:
        midi.send(NoteOn(44, 120))  # G sharp 2nd octave
        time.sleep(0.25)
        a_pitch_bend = PitchBend(random.randint(0, 16383))
        midi.send(a_pitch_bend)
        time.sleep(0.25)
        # note how a list of messages can be used
        midi.send([NoteOff("G#2", 120), ControlChange(3, 44)])
        time.sleep(0.5)
    print("Disconnected")
    print()
    ble.start_advertising(advertisement)
```

and for MIDI IN:

```
# SPDX-FileCopyrightText: 2021 ladyada for Adafruit Industries
# SPDX-License-Identifier: MIT

"""
This example acts as a keyboard to peer devices.
"""

import time
import adafruit_ble
from adafruit_ble.advertising.standard import ProvideServicesAdvertisement
import adafruit_midi

# These import auto-register the message type with the MIDI machinery.
# pylint: disable=unused-import
from adafruit_midi.control_change import ControlChange
from adafruit_midi.midi_message import MIDIUnknownEvent
from adafruit_midi.note_off import NoteOff
from adafruit_midi.note_on import NoteOn
from adafruit_midi.pitch_bend import PitchBend

import adafruit_ble_midi


# Use default HID descriptor
midi_service = adafruit_ble_midi.MIDIService()
advertisement = ProvideServicesAdvertisement(midi_service)

ble = adafruit_ble.BLERadio()
if ble.connected:
    for c in ble.connections:
        c.disconnect()

midi = adafruit_midi.MIDI(midi_out=midi_service, midi_in=midi_service, out_channel=0)

print("advertising")
ble.start_advertising(advertisement)

while True:
    print("Waiting for connection")
    while not ble.connected:
        pass
    print("Connected")
    while ble.connected:
        midi_in = midi.receive()
        while midi_in:
            if not isinstance(midi_in, MIDIUnknownEvent):
                print(time.monotonic(), midi_in)
            midi_in = midi.receive()
    print("Disconnected")
    print()
    ble.start_advertising(advertisement)
```


## ESPNOW

"ESPnow" is much more reliable than simple "OSC" through Wifi but it requires two ESP boards: one to transmit and another one to receive. More information here: https://docs.circuitpython.org/en/latest/shared-bindings/espnow/index.html

Transmitter code -> the message is built using a ```struct``` which has to have a match in size and combination of types to the struct expected in the receiver. In this case we transmit an ```int```, a ```float``` and two ```chars``` (1, 1.1, "hi")


```
import espnow
import time
import struct

#create ESPNOW instance
e = espnow.ESPNow()
peeradd = bytearray([0x48, 0x27, 0xe2, 0x59, 0x52, 0xe0])  ## Receiver MAC Address
peer = espnow.Peer(peeradd)
e.peers.append(peer)

while True:
    # the struct we transmit in the message is:
    #if2s -> int, float, 2 x chars -> check other types here
    # https://docs.python.org/3/library/struct.html
    var = struct.pack('if2s',1,1.1,"hi")
    e.send(var)
    
    time.sleep(1)
```

Receiver code -> receives the message and unpacks it with the known types of the struct (it has to match the sender struct)

```    
import espnow
import wifi
import struct
import usb_midi

import adafruit_midi
from adafruit_midi.note_off import NoteOff
from adafruit_midi.note_on import NoteOn

#set MIDI ports
print(usb_midi.ports)
midi = adafruit_midi.MIDI(
    midi_in=usb_midi.ports[0], in_channel=0, midi_out=usb_midi.ports[1], out_channel=0
)
print("Midi test: send a note on/off")

print("ESP NOW receiver running ")
print("Receiver MAC addr:", [hex(i) for i in wifi.radio.mac_address]) 

e = espnow.ESPNow()

while True:
    if e:
        packet = e.read()
        var = packet.msg
        # the struct we expect in the message is:
        #if2s -> int, float, 2 x chars -> check other types here
        # https://docs.python.org/3/library/struct.html
        s = struct.unpack('if2s', var) 
        print("received: ", s, "from :", packet.mac)
        midi.send(NoteOn(44, 120))  # G sharp 2nd octave
        time.sleep(0.5)
        # note how a list of messages can be used
        midi.send(NoteOff("G#2", 120))
        time.sleep(0.5)


```



## Waveforms

Simple sawtooth to the DAC1 output (s2 mini)

```
import board
from analogio import AnalogOut

analog_out = AnalogOut(board.IO17)

while True:
    # Count up from 0 to 65535, with 64 increment
    # which ends up corresponding to the DAC's 10-bit range
    for i in range(0, 65535, 64):
        analog_out.value = i
```

Having fun with chiptunes:

```
import board
from analogio import AnalogOut

analog_out = AnalogOut(board.IO17)

while True:
    # Count up from 0 to 65535, with 64 increment
    # which ends up corresponding to the DAC's 10-bit range
    for t in range(0,20):
        for i in range(0, 65535, 512):
            analog_out.value = i
    for t in range(0,20):
        for i in range(0, 65535, 256):
            analog_out.value = i
    for t in range(0,20):
        for i in range(0, 65535, 512):
            analog_out.value = i
```

A synth:
https://learn.adafruit.com/cpx-midi-controller/basic-synthesizer

# I2C sensors

## I2C Protocol

I2C is a two‑wire serial bus using SDA (data) and SCL (clock); a master talks to slaves by 7‑bit address. Multiple devices can share the same two wires; just ensure 3.3 V logic and a common ground with your board. The lines need pull‑up resistors to VCC; most dev boards/breakouts include them, so you usually just wire and go. Connect SCL→SCL, SDA→SDA, 3V3→VCC, GND→GND; avoid 5 V‑only sensors or mix‑voltage without level‑shifting.

In CircuitPython: create the bus with i2c = busio.I2C(board.SCL, board.SDA), then scan for devices. while not i2c.try_lock(): pass; print([hex(x) for x in i2c.scan()]); i2c.unlock(). Use a driver: mpu = mpu6500.MPU6500(i2c) and read: print(mpu.acceleration, mpu.gyro, mpu.temperature); if a device can be at 0x68 or 0x69, pass the correct address, and for painless locking prefer adafruit_bus_device.I2CDevice.

## I2C Sensor Scanner

It is often necessary to scan the I2C bus and check if the sensors are found, and their addresses. Here a code:

```
import time
import board
import busio

i2c = busio.I2C(board.IO8, board.IO9)  ##change here your SCL, SDA pins

while not i2c.try_lock():
    pass

try:
    while True:
        print(
            "I2C addresses found:",
            [hex(device_address) for device_address in i2c.scan()],
        )
        time.sleep(2)

finally:  # unlock the i2c bus when ctrl-c'ing out of the loop
    i2c.unlock()
```

## MPU-6050/MPU6500 Accel and Gyro

The MPU6050 is a 6‑DoF IMU with a 3‑axis accelerometer and 3‑axis gyroscope, delivering 16‑bit data over I2C at 0x68 (or 0x69 if AD0 is high).
It measures linear acceleration (including gravity) and angular rate; selectable ranges: ±2/4/8/16 g and ±250/500/1000/2000 °/s for different sensitivities. It has built‑in low‑pass filters and a temperature sensor help reduce noise and drift; fuse accel+gyro for stable orientation.

Application to musical interfaces: gesture‑to‑MIDI controllers (tilt/roll to CCs), air‑drumming and percussive triggers, wearable motion for performance expression, bow/hand tracking for articulation, synth parameter morphing by orientation, and motion‑controlled effects.

Wiring: SDA→SDA, SCL→SCL, GND→GND, 3V3→VCC; ensure 3.3 V logic unless your breakout includes level shifting/regulation.

In CircuitPython, create I2C with busio.I2C(board.SCL, board.SDA), instantiate a driver, and read acceleration/gyro for mapping to controls.

## Coding for MPU-6050/MPU6500 Accel and Gyro
There are two popular and cheap accelerometers+gyroscope models: MPU6050 (green or blue LED) and MPU6500 (red LED). Both are similar in features but each requires a different library to read their values. 

MPU6050: Copy the adafruit_mpu6050 library and adafruit_register from the Library Bundle to the lib folder.Connect the sensor to 3V, GND, SCL and SDA. Most ESP32s allow using any pin as SCL and SDL. In this case we use SCL->IO9 and SDA->IO8 but you can use any other. 

MPU6500: Copy the adafruit_register from the Library Bundle to the lib folder. The MPU6500 lib is not in the Bundle, we have created our own. Download it from this link: https://github.com/tamlablinz/learn-esp32/blob/master/libs/mpu6500.py Copy it to the lib folder.Connect the sensor to 3V, GND, SCL and SDA. Most ESP32s allow using any pin as SCL and SDL. In this case we use SCL->IO9 and SDA->IO8 but you can use any other. 

If you want to know more about how circuit python deals with I2C you can visit: https://docs.circuitpython.org/en/latest/shared-bindings/busio/#busio.I2C and https://learn.adafruit.com/circuitpython-basics-i2c-and-spi/i2c-devices

The codes are similar for 6050 and 6500:

```
#mpu6050

import time
import busio
import board
import adafruit_mpu6050

i2c = busio.I2C(board.IO9, board.IO8)

mpu = adafruit_mpu6050.MPU6050(i2c)

while True:
    print("Acceleration: X:%.2f, Y: %.2f, Z: %.2f m/s^2" % (mpu.acceleration))
    print("Gyro X:%.2f, Y: %.2f, Z: %.2f rad/s" % (mpu.gyro))
    print("Temperature: %.2f C" % mpu.temperature)
    print("")
    time.sleep(1)
```

```
#mpu6500

import time
import busio
import board
import mpu6500

i2c = busio.I2C(board.IO9, board.IO7)
mpu = mpu6500.MPU6500(i2c, accel_range=2, gyro_range=250)

while True:
    ax, ay, az = mpu.acceleration
    gx, gy, gz = mpu.gyro
    t = mpu.temperature
    print("Acceleration: X: %.2f, Y: %.2f, Z: %.2f m/s^2" % (ax, ay, az))
    print("Gyro: X: %.2f, Y: %.2f, Z: %.2f rad/s" % (gx, gy, gz))
    print("Temperature: %.2f C" % t)
    time.sleep(0.02)
```

Orientation in MIDI (adapt to your sensor MPU6050 or MPU6500)

```
import time
import busio
import board
from math import atan2, degrees
import adafruit_mpu6050

import usb_midi
import board
import adafruit_midi
from adafruit_midi.control_change import ControlChange

#set MIDI ports
print(usb_midi.ports)
midi = adafruit_midi.MIDI(
    midi_in=usb_midi.ports[0], in_channel=0, midi_out=usb_midi.ports[1], out_channel=0
)

i2c = busio.I2C(board.IO9, board.IO8)

sensor = adafruit_mpu6050.MPU6050(i2c)

def vector_2_degrees(x, y,l=False):
    if l:
        angle = degrees(atan2(y, x))
    else:
        angle = degrees(atan2(y, x))
    if angle < 0:
        angle += 360
    return angle

def get_inclination(_sensor):
    x, y, z = _sensor.acceleration
    return vector_2_degrees(x, z,True), vector_2_degrees(y, z), int(x),int(y),int(z)


x,y,z=0,0,0


while True:
    
    turn, ac,x,y,z = get_inclination(sensor)
    turn=int(turn/360*128)
    ac=int(ac)
    
    print(turn,ac,x,y,z,sep=" : ")
    midi.send(ControlChange(3,int(turn))) #65536 ->128
    time.sleep(0.1)

```


Calculate inclination angles between X and Y

```
import time
import busio
import board
from math import atan2, degrees
import adafruit_mpu6050

i2c = busio.I2C(board.IO9, board.IO8)

sensor = adafruit_mpu6050.MPU6050(i2c)

def vector_2_degrees(x, y,l=False):
    if l:
        angle = degrees(atan2(y, x))
    else:
        angle = degrees(atan2(y, x))
    if angle < 0:
        angle += 360
    return angle

def get_inclination(_sensor):
    x, y, z = _sensor.acceleration
    return vector_2_degrees(x, z,True), vector_2_degrees(y, z), int(x),int(y),int(z)


x,y,z=0,0,0


while True:
    
    turn, ac,x,y,z = get_inclination(sensor)
    turn=int(turn)
    ac=int(ac)
    
    print(turn,ac,x,y,z,sep=" : ")
    time.sleep(0.1)
```





## VL53LOx distance sensor

Copy the adafruit_vl53l0x library to the lib folder. Connect the sensor to 3V, GND, SCL and SDA.  Most ESP32s allow using any pin as SCL and SDL. In this case we use SCL->IO9 and SDA->IO8. 

More information about this library can be found here: https://github.com/adafruit/Adafruit_CircuitPython_VL53L0X

```

import time

import board
import busio

import adafruit_vl53l0x

# Initialize I2C bus and sensor.
i2c = busio.I2C(board.IO9, board.IO8)
vl53 = adafruit_vl53l0x.VL53L0X(i2c)

# Optionally adjust the measurement timing budget to change speed and accuracy.
# See the example here for more details:
#   https://github.com/pololu/vl53l0x-arduino/blob/master/examples/Single/Single.ino
# For example a higher speed but less accurate timing budget of 20ms:
# vl53.measurement_timing_budget = 20000
# Or a slower but more accurate timing budget of 200ms:
# vl53.measurement_timing_budget = 200000
# The default timing budget is 33ms, a good compromise of speed and accuracy.

# Main loop will read the range and print it every second.
while True:
    print("Range: {0}mm".format(vl53.range))
    time.sleep(1.0)

```
## ICM20948 9-DOF
I have tried the adafruit icm20x library, with the pimoroni icm20948 sensor, and it works quite well. However, the default i2c address (0x69) must be changed to 0x68. WHO_AM_I is OXEA. 

Unfortunately accessing the DMP seems complicated to activate quaternion calculation. 

```

import time

import board
import busio
import adafruit_icm20x

i2c = board.I2C()  # uses board.SCL and board.SDA
# i2c = board.STEMMA_I2C()  # For using the built-in STEMMA QT connector on a microcontroller

#i2c = busio.I2C(board.SCL, board.SDA)
icm = adafruit_icm20x.ICM20948(i2c,address=0x68)

while True:
    print("Acceleration: X:{:.2f}, Y: {:.2f}, Z: {:.2f} m/s^2".format(*icm.acceleration))
    print("Gyro X:{:.2f}, Y: {:.2f}, Z: {:.2f} rads/s".format(*icm.gyro))
    print("Magnetometer X:{:.2f}, Y: {:.2f}, Z: {:.2f} uT".format(*icm.magnetic))
    print("")
    time.sleep(0.01)
```

## 9-Axis IMU (MPUs etc)
9-Axis MotionTracking has become a key function in many consumer electronics devices including smartphones, tablets, and wearables. However many models are expensive, and the cheaper ones often are fakes of the original, mixing 6-DOF IMUs with other magnetometers. 

Unfortunately, it is often necessary to work with low level register writing/reading as libraries offered by Circuitpython are often not applicable to different models. 

First step is discovering what your I2C device contains reading the WHO_AM_I register, usually at 0x75:

```
import busio
import board
from adafruit_bus_device.i2c_device import I2CDevice

DEVICE_ADDRESS = 0x68  # device address of MPU6500
WHO_AM_I = 0x75  # device id register -> look the datasheet of your sensor

# The follow is for I2C communications
comm_port = busio.I2C(board.IO7, board.IO6)
device = I2CDevice(comm_port, DEVICE_ADDRESS)

with device as bus_device:
    bus_device.write(bytes([WHO_AM_I]))
    result = bytearray(1)
    bus_device.readinto(result)

print("WHO_AM_I:", hex(result[0]), "decimal:", result[0])
```
WHO_AM_I results:

* MPU6500 + magnetometer ->```0x70``` 
* MPU6050 ->```0x68``` 
* ICM20948 ->```0xEA``` 

For 9-DOFs:
* The 9265 contains a MPU6500 + a magnetometer AK8963
* The 9250 contains a MPU6050 + a magnetometer AK8963



## Website Reading

```
import time
import ipaddress
import wifi
import socketpool
import ssl
import adafruit_requests
import adafruit_requests as requests

ssid="xxxxx"
passwd="xxxxxx"

print('Hello World!')

for network in wifi.radio.start_scanning_networks():
    print(network, network.ssid, network.channel)
wifi.radio.stop_scanning_networks()

print("joining network...")
print(wifi.radio.connect(ssid=ssid,password=passwd))
# the above gives "ConnectionError: Unknown failure" if ssid/passwd is wrong

print("my IP addr:", wifi.radio.ipv4_address)

print("pinging 1.1.1.1...")
ip1 = ipaddress.ip_address("1.1.1.1")
print("ip1:",ip1)
print("ping:", wifi.radio.ping(ip1))


pool = socketpool.SocketPool(wifi.radio)
request = adafruit_requests.Session(pool, ssl.create_default_context())

print("Fetching wifitest.adafruit.com...");
response = request.get("http://wifitest.adafruit.com/testwifi/index.html")
print(response.status_code)
print(response.text)

print("Fetching http://www.elpais.com");
response = request.get("http://www.elpais.com")
print(response.status_code)
#print(response.json())
print(response.text[:2500])
```

# Signal Conditioning

Sensor signal conditioning is crucial because raw sensor outputs are often noisy, biased, or non-linear, which can lead to unstable or unmusical control when mapped directly to parameters (like MIDI CC). Proper conditioning converts imperfect measurements into reliable, responsive signals that feel good to play, remain consistent across environments, and make efficient use of limited control resolution.

It also helps manage latency, jitter, and bandwidth: smoothing and rate limiting reduce “zipper noise,” while detection logic prevents spurious triggers. With calibration and normalization, you guarantee full-scale use of the target range (0–127 for MIDI), and with tailored curves you can shape expressivity to the performer’s intent.

Here some typical techniques: 

    - Calibration (offset/gain): Measure baseline and span to correct bias and scale readings to a usable range.

    - Normalization: Map raw values into a standardized 0–1 domain for consistent downstream processing.

    - Linearization: Correct sensor non-linearities using piecewise or lookup-table mappings.

    - Nonlinear curves (gamma/logistic): Shape sensitivity to favor fine control in low or mid regions.

    - Low-pass filtering (EMA/moving average): Smooth noise and jitter at the cost of some latency.

    - Median/outlier rejection: Remove spikes without smearing edges as much as averaging does.

    - High-pass/DC-block: Remove slow baseline drift to emphasize changes and gestures.

    - Debounce (buttons/switches): Suppress rapid toggling from mechanical bounce.

    - Hysteresis and deadband: Separate on/off thresholds or ignore tiny changes to prevent chatter.

    - Slew limiting: Constrain rate of change to avoid abrupt jumps and zipper artifacts.

    - Drift/baseline tracking: Slowly adapt the ground level to environmental changes.

    - Oversampling/averaging: Improve effective resolution by sampling faster and averaging.

    - Quantization and dithering: Map to discrete steps (e.g., 7-bit MIDI) and reduce stepping artifacts.

    - Rate limiting and change detection: Throttle message frequency and send only meaningful updates.

Let's build a simple example with capacitive touch around some of these techniques:

## Range transformation

```
import time
import board
import touchio
import usb_midi
from adafruit_midi import MIDI
from adafruit_midi.control_change import ControlChange

# -----------------------------------------
# CONFIGURE THESE
# -----------------------------------------
TOUCH_PIN = board.IO5       # change to a touch-capable pin on your board
MIDI_CC_NUM = 1             # CC number to send (e.g., Mod Wheel)
TX_RATE = 0.02
LAST_LOOP_TIME = -1
# -----------------------------------------
# SETUP
# -----------------------------------------
touch = touchio.TouchIn(TOUCH_PIN)
midi = MIDI(midi_out=usb_midi.ports[1], out_channel=0)

# -----------------------------------------
# FUNCTIONS
# -----------------------------------------
"""Maps a value x from range [input_min, input_max] to [output_min, output_max]."""
def transform_range(x, input_min, input_max, output_min, output_max):
    if input_max == input_min:
        raise ValueError("input range has zero span")
    return output_min + ( (x - input_min) * (output_max - output_min) ) / (input_max - input_min)



# -----------------------------------------
# SENSOR READING LOOP
# -----------------------------------------
while True:
    
    now = time.monotonic()
    if now >= LAST_LOOP_TIME + TX_RATE:
        
        #perform normalization to range (0,127)
        touch_normalized = transform_range(touch.raw_value, 0, 65535, 0, 127) 
        
        print(touch_normalized) #transmit both filtered values
        
        # what is the result?
        # what is its range?
        # can you send it as it is to MIDI?
        # how can we improve it?
        
        LAST_LOOP_TIME = time.monotonic()
```

## Range transformation and rounding for MIDI

```
import time
import board
import touchio
import usb_midi
from adafruit_midi import MIDI
from adafruit_midi.control_change import ControlChange

# -----------------------------------------
# CONFIGURE THESE
# -----------------------------------------
TOUCH_PIN = board.IO5       # change to a touch-capable pin on your board
MIDI_CC_NUM = 1             # CC number to send (e.g., Mod Wheel)
TX_RATE = 0.02
LAST_LOOP_TIME = -1
# -----------------------------------------
# SETUP
# -----------------------------------------
touch = touchio.TouchIn(TOUCH_PIN)
midi = MIDI(midi_out=usb_midi.ports[1], out_channel=0)

# -----------------------------------------
# FUNCTIONS
# -----------------------------------------
"""Maps a value x from range [input_min, input_max] to [output_min, output_max]."""
def transform_range(x, input_min, input_max, output_min, output_max):
    if input_max == input_min:
        raise ValueError("input range has zero span")
    return output_min + ( (x - input_min) * (output_max - output_min) ) / (input_max - input_min)


# -----------------------------------------
# SENSOR READING LOOP
# -----------------------------------------
while True:
    
    now = time.monotonic()
    if now >= LAST_LOOP_TIME + TX_RATE:
        
        #perform normalization to range (0,127)
        touch_normalized = transform_range(touch.raw_value, 0, 65535, 0, 127) 
        
        #perform precision reduction and round last decimal
        touch_rounded = round(touch_normalized, 1)  #last argument is the number of decimals
        #touch_rounded = round(touch_normalized, 0)
        
        #transform to an int to remove all decimals 
        #touch_rounded = int(touch_rounded)
        
        print(touch_rounded) #transmit both filtered values
        
        # what is the result?
        # what is its range?
        # can you send it as it is to MIDI?
        # how can we improve it?
        
        LAST_LOOP_TIME = time.monotonic()
```

## Calibration

```
import time
import board
import touchio
import usb_midi
from adafruit_midi import MIDI
from adafruit_midi.control_change import ControlChange

# -----------------------------------------
# CONFIGURE THESE
# -----------------------------------------
TOUCH_PIN = board.IO5       # change to a touch-capable pin on your board
MIDI_CC_NUM = 1             # CC number to send (e.g., Mod Wheel)
TX_RATE = 0.02
LAST_LOOP_TIME = -1
CALIBRATION_TIME = 5.0     # seconds

# -----------------------------------------
# SETUP
# -----------------------------------------
touch = touchio.TouchIn(TOUCH_PIN)
midi = MIDI(midi_out=usb_midi.ports[1], out_channel=0)

# -----------------------------------------
# FUNCTIONS
# -----------------------------------------
"""Maps a value x from range [input_min, input_max] to [output_min, output_max]."""
def transform_range(x, input_min, input_max, output_min, output_max):
    if input_max == input_min:
        raise ValueError("input range has zero span")
    return output_min + ( (x - input_min) * (output_max - output_min) ) / (input_max - input_min)


# -----------------------------------------
# CALIBRATION (10 seconds)
# -----------------------------------------
print("Calibration: 5s. Leave sensor untouched at first, then touch/gesture to capture max.")
start = time.monotonic()
r_min = None
r_max = None

# Record min/max of raw touch readings over the calibration window
while True:
    r = touch.raw_value  # integer capacitance reading
    if r_min is None:
        r_min = r
        r_max = r
    else:
        if r < r_min:
            r_min = r
        if r > r_max:
            r_max = r

    if time.monotonic() - start >= CALIBRATION_TIME:
        break
    time.sleep(0.005)  # small delay to avoid hammering the sensor

# Safety: ensure non-zero span
span = r_max - r_min
if span < 5:
    # If we saw little variation, expand span a bit to avoid divide-by-zero
    span = max(span, 1)
    print("Warning: low span during calibration. Consider touching the sensor during calibration.")

print("Calibration complete.")
print("Ground level (min):", r_min)
print("Peak level (max):", r_max)
print("Span:", span)



# -----------------------------------------
# SENSOR READING LOOP
# -----------------------------------------
while True:
    
    now = time.monotonic()
    if now >= LAST_LOOP_TIME + TX_RATE:
        
        #perform normalization to range (0,127)
        touch_normalized = transform_range(touch.raw_value, r_min, r_max, 0, 127) 
        
        #perform precision reduction and round last decimal
        touch_rounded = round(touch_normalized, 1)  #last argument is the number of decimals
        #touch_rounded = round(touch_normalized, 0)
        
        #transform to an int to remove all decimals 
        #touch_rounded = int(touch_rounded)
        
        print(touch_rounded) #transmit both filtered values
        
        # what is the result?
        # what is its range?
        # can you send it as it is to MIDI?
        # how can we improve it?
        
        LAST_LOOP_TIME = time.monotonic()
```
## Calibration and Clamping

```
import time
import board
import touchio
import usb_midi
from adafruit_midi import MIDI
from adafruit_midi.control_change import ControlChange

# -----------------------------------------
# CONFIGURE THESE
# -----------------------------------------
TOUCH_PIN = board.IO5       # change to a touch-capable pin on your board
MIDI_CC_NUM = 1             # CC number to send (e.g., Mod Wheel)
TX_RATE = 0.02
LAST_LOOP_TIME = -1
CALIBRATION_TIME = 5.0     # seconds

# -----------------------------------------
# SETUP
# -----------------------------------------
touch = touchio.TouchIn(TOUCH_PIN)
midi = MIDI(midi_out=usb_midi.ports[1], out_channel=0)

# -----------------------------------------
# FUNCTIONS
# -----------------------------------------
"""Maps a value x from range [input_min, input_max] to [output_min, output_max]."""
def transform_range(x, input_min, input_max, output_min, output_max):
    if input_max == input_min:
        raise ValueError("input range has zero span")
    return output_min + ( (x - input_min) * (output_max - output_min) ) / (input_max - input_min)

def clamp(x, lo, hi):
    # If bounds are reversed, swap them
    if lo > hi:
        lo, hi = hi, lo
    if x < lo:
        return lo
    if x > hi:
        return hi
    return x

# -----------------------------------------
# CALIBRATION (10 seconds)
# -----------------------------------------
print("Calibration: 5s. Leave sensor untouched at first, then touch/gesture to capture max.")
start = time.monotonic()
r_min = None
r_max = None

# Record min/max of raw touch readings over the calibration window
while True:
    r = touch.raw_value  # integer capacitance reading
    if r_min is None:
        r_min = r
        r_max = r
    else:
        if r < r_min:
            r_min = r
        if r > r_max:
            r_max = r

    if time.monotonic() - start >= CALIBRATION_TIME:
        break
    time.sleep(0.005)  # small delay to avoid hammering the sensor

# Safety: ensure non-zero span
span = r_max - r_min
if span < 5:
    # If we saw little variation, expand span a bit to avoid divide-by-zero
    span = max(span, 1)
    print("Warning: low span during calibration. Consider touching the sensor during calibration.")

print("Calibration complete.")
print("Ground level (min):", r_min)
print("Peak level (max):", r_max)
print("Span:", span)



# -----------------------------------------
# SENSOR READING LOOP
# -----------------------------------------
while True:
    
    now = time.monotonic()
    if now >= LAST_LOOP_TIME + TX_RATE:
        
        #perform normalization to range (0,127)
        touch_normalized = transform_range(touch.raw_value, r_min, r_max, 0, 127) 
        
        #perform precision reduction and round last decimal
        touch_rounded = round(touch_normalized, 1)  #last argument is the number of decimals
        #touch_rounded = round(touch_normalized, 0)
        
        #transform to an int to remove all decimals 
        #touch_rounded = int(touch_rounded)
        
        #clamp to keep sensor value between 0 and 127
        touch_clamped = clamp(touch_rounded, 0, 127)
        
        print(touch_clamped) #transmit both filtered values
        
        # what is the result?
        # what is its range?
        # can you send it as it is to MIDI?
        # how can we improve it?
        
        LAST_LOOP_TIME = time.monotonic()
```

## Smoothing

```
import time
import board
import touchio
import usb_midi
from adafruit_midi import MIDI
from adafruit_midi.control_change import ControlChange

# -----------------------------------------
# CONFIGURE THESE
# -----------------------------------------
TOUCH_PIN = board.IO5       # change to a touch-capable pin on your board
MIDI_CC_NUM = 1             # CC number to send (e.g., Mod Wheel)
TX_RATE = 0.02
LAST_LOOP_TIME = -1
CALIBRATION_TIME = 5.0     # seconds
alpha = 0.4  # smoothing factor (0-1) (higher faster but less smooth)
touch_filtered = 0 #a value to begin with
# -----------------------------------------
# SETUP
# -----------------------------------------
touch = touchio.TouchIn(TOUCH_PIN)
midi = MIDI(midi_out=usb_midi.ports[1], out_channel=0)

# -----------------------------------------
# FUNCTIONS
# -----------------------------------------
"""Maps a value x from range [input_min, input_max] to [output_min, output_max]."""
def transform_range(x, input_min, input_max, output_min, output_max):
    if input_max == input_min:
        raise ValueError("input range has zero span")
    return output_min + ( (x - input_min) * (output_max - output_min) ) / (input_max - input_min)

def clamp(x, lo, hi):
    # If bounds are reversed, swap them
    if lo > hi:
        lo, hi = hi, lo
    if x < lo:
        return lo
    if x > hi:
        return hi
    return x

def smoothing(x, y_prev, alpha):
    # Clamp alpha to [0, 1] for safety
    if alpha <= 0:
        return y_prev if y_prev is not None else x
    if alpha >= 1:
        return x
    # Initialize on first call if needed
    if y_prev is None:
        return x
    return alpha * x + (1.0 - alpha) * y_prev
            
# -----------------------------------------
# CALIBRATION (10 seconds)
# -----------------------------------------
print("Calibration: 5s. Leave sensor untouched at first, then touch/gesture to capture max.")
start = time.monotonic()
r_min = None
r_max = None

# Record min/max of raw touch readings over the calibration window
while True:
    r = touch.raw_value  # integer capacitance reading
    if r_min is None:
        r_min = r
        r_max = r
    else:
        if r < r_min:
            r_min = r
        if r > r_max:
            r_max = r

    if time.monotonic() - start >= CALIBRATION_TIME:
        break
    time.sleep(0.005)  # small delay to avoid hammering the sensor

# Safety: ensure non-zero span
span = r_max - r_min
if span < 5:
    # If we saw little variation, expand span a bit to avoid divide-by-zero
    span = max(span, 1)
    print("Warning: low span during calibration. Consider touching the sensor during calibration.")

print("Calibration complete.")
print("Ground level (min):", r_min)
print("Peak level (max):", r_max)
print("Span:", span)



# -----------------------------------------
# SENSOR READING LOOP
# -----------------------------------------
while True:
    
    now = time.monotonic()
    if now >= LAST_LOOP_TIME + TX_RATE:
        
        #perform normalization to range (0,127)
        touch_normalized = transform_range(touch.raw_value, r_min, r_max, 0, 127) 
        
        #perform smoothing
        touch_filtered = smoothing(touch_normalized, touch_filtered, alpha)
        print("filtering: ", touch_normalized, touch_filtered)

        
        #perform precision reduction and round last decimal
        touch_rounded = round(touch_normalized, 1)  #last argument is the number of decimals
        #touch_rounded = round(touch_normalized, 0)
        
        #transform to an int to remove all decimals 
        #touch_rounded = int(touch_rounded)
        
        #clamp to keep sensor value between 0 and 127
        touch_clamped = clamp(touch_rounded, 0, 127)
        
        #print(touch_clamped) #transmit both filtered values
        
        # what is the result?
        # what is its range?
        # can you send it as it is to MIDI?
        # how can we improve it?
        
        LAST_LOOP_TIME = time.monotonic()
```

# Internet of Things

## Connect to Adafruit IO via MQTT

```
# SPDX-FileCopyrightText: 2021 ladyada for Adafruit Industries
# SPDX-License-Identifier: MIT

import os
import time
import ssl
import socketpool
import wifi
import adafruit_minimqtt.adafruit_minimqtt as MQTT

# Add settings.toml to your filesystem CIRCUITPY_WIFI_SSID and CIRCUITPY_WIFI_PASSWORD keys
# with your WiFi credentials. DO NOT share that file or commit it into Git or other
# source control.

# Set your Adafruit IO Username, Key and Port in settings.toml
# (visit io.adafruit.com if you need to create an account,
# or if you need your Adafruit IO key.)
aio_username = os.getenv("aio_username")
aio_key = os.getenv("aio_key")

print(f"Connecting to {os.getenv('CIRCUITPY_WIFI_SSID')}")
wifi.radio.connect(
    os.getenv("CIRCUITPY_WIFI_SSID"), os.getenv("CIRCUITPY_WIFI_PASSWORD")
)
print(f"Connected to {os.getenv('CIRCUITPY_WIFI_SSID')}!")
### Feeds ###

# Setup a feed named 'photocell' for publishing to a feed
photocell_feed = aio_username + "/feeds/photocell"

# Setup a feed named 'onoff' for subscribing to changes
onoff_feed = aio_username + "/feeds/onoff"

### Code ###


# Define callback methods which are called when events occur
# pylint: disable=unused-argument, redefined-outer-name
def connected(client, userdata, flags, rc):
    # This function will be called when the client is connected
    # successfully to the broker.
    print(f"Connected to Adafruit IO! Listening for topic changes on {onoff_feed}")
    # Subscribe to all changes on the onoff_feed.
    client.subscribe(onoff_feed)


def disconnected(client, userdata, rc):
    # This method is called when the client is disconnected
    print("Disconnected from Adafruit IO!")


def message(client, topic, message):
    # This method is called when a topic the client is subscribed to
    # has a new message.
    print(f"New message on topic {topic}: {message}")


# Create a socket pool
pool = socketpool.SocketPool(wifi.radio)
ssl_context = ssl.create_default_context()

# If you need to use certificate/key pair authentication (e.g. X.509), you can load them in the
# ssl context by uncommenting the lines below and adding the following keys to the "secrets"
# dictionary in your secrets.py file:
# "device_cert_path" - Path to the Device Certificate
# "device_key_path" - Path to the RSA Private Key
# ssl_context.load_cert_chain(
#     certfile=secrets["device_cert_path"], keyfile=secrets["device_key_path"]
# )

# Set up a MiniMQTT Client
mqtt_client = MQTT.MQTT(
    broker="io.adafruit.com",
    port=1883,
    username=aio_username,
    password=aio_key,
    socket_pool=pool,
    ssl_context=ssl_context,
)

# Setup the callback methods above
mqtt_client.on_connect = connected
mqtt_client.on_disconnect = disconnected
mqtt_client.on_message = message

# Connect the client to the MQTT broker.
print("Connecting to Adafruit IO...")
mqtt_client.connect()

photocell_val = 0
while True:
    # Poll the message queue
    mqtt_client.loop()

    # Send a new message
    print(f"Sending photocell value: {photocell_val}...")
    mqtt_client.publish(photocell_feed, photocell_val)
    print("Sent!")
    photocell_val += 10
    time.sleep(5)

```

## Stepper Motor Control

Use a 28BYJ-48 stepper motor (2048 steps, max 50RPM) with an ESP32 and ULN2003 driver

```
import time
import board
import digitalio

## Define PINS
pin1 = digitalio.DigitalInOut(board.IO21)
pin2 = digitalio.DigitalInOut(board.IO18)
pin3 = digitalio.DigitalInOut(board.IO16)
pin4 = digitalio.DigitalInOut(board.IO17)
pin1.direction = digitalio.Direction.OUTPUT
pin2.direction = digitalio.Direction.OUTPUT
pin3.direction = digitalio.Direction.OUTPUT
pin4.direction = digitalio.Direction.OUTPUT

#Define steps per rotation
stepsperrot = 2048

button1 = digitalio.DigitalInOut(board.IO4)


def statefromsteppin(pin, step):
    #   step 1 2 3 4
    # pin 1  1 1 0 0
    # pin 2  0 1 1 0
    # pin 3  0 0 1 1
    # pin 4  1 0 0 1
    #
    Offset = [1, 0, 3, 2]
    Timing = [0, 1, 1, 0]
    TPOS = ((step - 1) % 4 + Offset[pin - 1]) % 4
    if Timing[TPOS] == 1:
        return True
    else:
        return False

def rotatestepsatrpm(steps, rpm):
    if steps >= 1:
        for i in range(1, steps + 1):
            firepins(i)
            time.sleep(60 / (rpm * stepsperrot))
    if steps <= 1:
        for i in range(-1, steps - 1, -1):
            firepins(i)
            time.sleep(60 / (rpm * stepsperrot))

def firepins(nextstep):
    print("Step:{}".format(nextstep))
    pin1.value = statefromsteppin(1, nextstep)
    pin2.value = statefromsteppin(2, nextstep)
    pin3.value = statefromsteppin(3, nextstep)
    pin4.value = statefromsteppin(4, nextstep)
    
# Rotate Stepper 1 full turn in each direction, pausing 30 sec between directions
forwardRPM=40
backwardsRPM=30

rotatestepsatrpm(stepsperrot, forwardRPM)
time.sleep(2)
rotatestepsatrpm(-1 * stepsperrot, backwardsRPM)
time.sleep(2)

```

# More Code

I have found more tips, tricks and code at the following links:

https://github.com/todbot/circuitpython-tricks