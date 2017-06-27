The StayFocussed project is based upon the pre-existing hardware setup from the long-term HHZ IoT project.

### Used Hardware
* CO2 Sensor: MQ135
* Brightness Sensor: BH1750
* Philips Hue
* Raspberry Pi 3 running Home-Assistant (0.35.3) on Raspbian Jessie Lite (Kernel 4.4)
* Gateway (Arduino Nano)
* Radio Module: NRF24L01+

### Decision to use Home Assistant

The existing sensor infrastructure in the HHZ is already connected to the Home Assistant IoT Platform which makes the usage of sensor data fairly straightforward. Furthermore, Home Assistant offers a number of useful integrations, e.g. a REST API,  and so we decided to use it as main platform for our project development.

### Architecture

![Architecture](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/Architecture/Architecture.png)


### IoT Platform Functionality
Our solution matches the typical architecture of an IoT Platform.
Core Elements of an IoT Platform are:

**Device Management:** Home Assistant is the central node for all involved devices. All sensors and the Philips Hue are integrated directly, while mobile devices of students and lecturers are integrated via the Home Assistant REST API and the Telegram / web site frontend. New devices can easily be integrated.

**Business Rules:** The business rules of our IoT solution are split into Telegram-related rules (like reacting to user commands received by the Telegram bot) and other logic. Telegram-related rules are handled in a Python script that runs on the Raspberry Pi, whereas all other business rules are defined in the automations.yaml file and processed in Home Assistant.

**Process Engine:** The correct sequence of process steps is ensured by using automations that only trigger when certain conditions are fulfilled.

**Data Service Integration:** Our solution considers real-world data sensors as well as social sensors (user input) from several sources, namely the web site and via Telegram. This multi-sided input enables flexible access and high convenience for the users as well as a sophisticated scoring.