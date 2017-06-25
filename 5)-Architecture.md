The StayFocussed project is based upon the pre-existing hardware setup from the long-term HHZ IoT project.

**Used Hardware:**
* CO2 Sensor
* Brightness Sensor
* Philips Hue
* Raspberry Pi 3 (Home Assistant, Web Server installed)
* Gateway (Arduino Nano)
* Radio Module

**Decision to use Home Assistant**

The existing sensor infrastructure in the HHZ is already connected to the Home Assistant IoT Platform, which makes the usage of sensor data fairly straightforward. Furthermore, Home Assistant offers a number of useful integrations, e.g. a REST API,  and so we decided to use it as main platform for our project development.

**Architecture:**

![Architecture](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/Architecture/Architecture.png)