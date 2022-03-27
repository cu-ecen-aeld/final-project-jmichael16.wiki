# Overview
## Motivation
The transition to the Internet of Things (IoT) has given rise to massive new markets with serious growth potential for industrial, Heathcare, and consumer products alike. Combining the data from all of these connected devices with the predictive analytics and massive compute capability of the cloud leaves no surprise that the global IoT market is estimated to reach [1,842 Billion by 2028][1]. As the world transitions to a future where every new product is connected to the internet, there are many legacy devices that remain in the dark. These devices often use a serial communication protocol such as UART to print log messages so that a technician could determine failure or acquire those logs in the field. The purpose of this project is to create a device which can transmit/receive UART messages and then pass them on to an MQTT broker, effectively "IoT-ifying" the legacy hardware. 

## Project Goals


## Hardware Block Diagram
The hardware block diagram is shown below:
[[/images/hardware_block_diagram.png|Hardware Block Diagram]]

# Target Build System
The target build system is Yocto. 

# Hardware Platform
The hardware platform is the Raspberry Pi 4 Model B. This will not be borrowed from the department. 

# Open Source Projects Used
This project will rely on the [Yocto Project](https://www.yoctoproject.org/) for building the Linux kernel and software image for the Raspberry Pi. Several Yocto components will be required (dunfell branch):
- [Poky](https://git.yoctoproject.org/poky/?h=dunfell) 
- [Raspberry Pi BSP layer](https://git.yoctoproject.org/meta-raspberrypi/log/?h=dunfell)
- [OpenEmbedded layer](https://git.openembedded.org/meta-openembedded?h=dunfell)

Optionally: 
- [Security tooling layer](https://git.yoctoproject.org/meta-security/?h=dunfell)

For the MQTT protocol:
- [Mosquitto](https://github.com/eclipse/mosquitto)

# Previously Discussed Content
TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the aesdsocket or aesdchar componets either partially or completely.

The Yocto build from assignment 6 and associated build scripts will be used where applicable. 

# New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

The new content associated with the project includes:
- Yocto build for the Raspberry Pi 4.
- UART setup and configuration.
- MQTT servers and brokers

# Shared Material
I plan to leverage the applicable portions of this [Raspberry Pi Setup guide](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki) from a previous semester as a reference. Specifically, I will need to complete the steps associated with building the Yocto image and WiFi and SSH configuration. 

# Source Code Organization
The source code will be hosted at two repositories:
- [Yocto Repository](https://github.com/cu-ecen-aeld/final-project-jmichael16)
- [Application Repo TBD](TBD)

# Schedule Page
See the [Project Schedule Page](Project-Schedule).

# References
[1]: https://www.globenewswire.com/news-release/2022/01/13/2366783/0/en/Global-Internet-of-Things-IoT-Market-Size-To-Hit-USD-1-842-Billion-by-2028-at-a-24-5-CAGR-Growth-with-COVID-19-Analysis-Facts-Factors.html