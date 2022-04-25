# Overview
This page provide's an overview of Jake's contribution to the AESD Final Project MQTTify

# Video Outline
See the demonstration on Youtube here: https://www.youtube.com/watch?v=UqJnXZpL5-g

The video demonstrates:
* System overview and hardware block diagram
* Use case discussion and data flow through system
* Demonstration of test topic publish and subscribe on GUI application
* SSH to Raspberry Pi 4B image and running mqttify program 
* Transmitting messages from Pico via RPi 4 to desktop client
* Receiving messages from Pico via RPi 4 to desktop client
* Wrap up

## Challenges
My most difficult challenges when implementing this project were:
* Getting the yocto image configured properly: SSH/wpa_supplicant config and UART dt_overlay
* Libmosquitto kept failing when connecting to cloud broker, so I switched to Paho

## Lessons Learned
The most important topics I learned from this project were:
* A great deal of general knowledge about the MQTT pub/sub messaging protocol. This included the vocabulary such as topics, messages, Clients, Brokers, etc. 
* How to debug issues with Yocto and how to bringup a platform with limited software. Started with the ethernet connection for simplicity, then added Wifi, UART, and the final application.
* Low-level serial port communication in C. This included setting up configuration settings, verifying that the correct device overlay was making it to the image, and using the correct serial port because the default /dev/ttyAMA0 has a shell. Then, how to read and write from/to the device file.
* Development of a GUI with Python and Tkinter. This required programming asynchronous, object oriented code. 
