# Overview
## Motivation
The transition to the Internet of Things (IoT) has given rise to massive new markets with serious growth potential for industrial, Heathcare, and consumer products alike. Combining the data from all of these connected devices with the predictive analytics and massive compute capability of the cloud leaves no surprise that the global IoT market is estimated to reach [1,842 Billion by 2028](https://www.globenewswire.com/news-release/2022/01/13/2366783/0/en/Global-Internet-of-Things-IoT-Market-Size-To-Hit-USD-1-842-Billion-by-2028-at-a-24-5-CAGR-Growth-with-COVID-19-Analysis-Facts-Factors.html). As the world transitions to a future where every new product is connected to the internet, there are many legacy devices that remain in the dark. These devices often use a serial communication protocol such as UART to print log messages so that a technician could determine failure or acquire those logs in the field. The purpose of this project is to create an MQTT client which can transmit/receive UART messages and then pass them on to an MQTT broker, effectively "MQTT-ifying" the legacy hardware. 

## Project Goals
The goals for this project are listed below:
- Build a custom Yocto image for the Raspberry Pi 4B
- Write an application for the Raspberry Pi 4B as an MQTT Client which acquires serial logs/prints from UART and publishes them as MQTT messages
- View the MQTT messages on an MQTT Client subscriber 
- Configure and run an MQTT broker for message passing (using [HiveMQ](https://www.hivemq.com/mqtt-cloud-broker/) as a cloud broker)
- Design and implement a GUI which acts as a MQTT Client and provides a method to publish and subscribe to topics 

## Hardware Block Diagram
The hardware block diagram is shown below:
[[/images/hardware_block_diagram.png|Hardware Block Diagram]]

# Target Build System
The target build system is Yocto. You can see the yocto build files [here](https://github.com/cu-ecen-aeld/final-project-jmichael16).

# Hardware Platform
The main hardware platform is the Raspberry Pi 4 Model B. This will not be borrowed from the department, I owned it previously. I will also be using a Raspberry Pi Pico with rudimentary firmware to act as the "legacy device" while testing my application. [HiveMQ](https://www.hivemq.com/mqtt-cloud-broker/) will act as the MQTT Broker which runs on Azure cloud. This allows a secondary client (x86 laptop/desktop) to also publish and subscribe to the topics that the Raspberry Pi exposes. A simple GUI client application written in Python 3 with Tkinter exposes this functionality. 

# Open Source Projects Used
This project will rely on the [Yocto Project](https://www.yoctoproject.org/) for building the Linux kernel and software image for the Raspberry Pi. Several Yocto components will be required (dunfell branch):
- [Poky](https://git.yoctoproject.org/poky/?h=dunfell) 
- [Raspberry Pi BSP layer](https://git.yoctoproject.org/meta-raspberrypi/log/?h=dunfell)
- [OpenEmbedded layer](https://git.openembedded.org/meta-openembedded?h=dunfell)

Optionally: 
- [Security tooling layer](https://git.yoctoproject.org/meta-security/?h=dunfell)

MQTT library:
- [Paho](https://www.eclipse.org/paho/) is included in OpenEmbedded

# Previously Discussed Content
The Yocto build from assignment 6 and associated build scripts will be used where applicable. I do not forsee the use of the aesdsocket or aesdchar components, but will update this wiki if these become necessary for the application. 

# New Content
The new content associated with the project includes:
- Yocto build for the Raspberry Pi 4
- UART setup and configuration in device tree and application code in C
- MQTT clients using the Paho MQTT libraries (C, Python)
- MQTT cloud brokers ([HiveMQ](https://www.hivemq.com/))
- Building a GUI with Python and Tkinter

# Shared Material
I plan to leverage the applicable portions of this [Raspberry Pi Setup guide](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki) from a previous semester as a reference. Specifically, I will need to complete the steps associated with building the Yocto image and WiFi and SSH configuration. 

# Source Code Organization
The source code will be hosted at two repositories:
- [Yocto Repository](https://github.com/cu-ecen-aeld/final-project-jmichael16)
- [MQTT-ify Application Repo](https://github.com/jmichael16/MQTT-ify.git)

# Schedule Page
See the [Project Schedule Page](Project-Schedule).

