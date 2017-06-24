**IoT Platform Functionality**
The following chapter describes how our solution matches the typical architecture of an IoT Platform (08/14-15).
Core Elements of an IoT Platform are 
Device Management: Home Assistant is the central node for all involved devices. All sensors and the Philips Hue are integrated directly, while mobiles of students and lecturers are integrated via the Home Assistant REST API and the Telegram / Web site frontend. New devices can easily be integrated.
Business Rules: The business rules of our IoT solution are split into Telegram-related rules (like reacting to user commands received by the Telegram bot) and other logic. Telegram-related rules are handled in a Python script that runs on the Raspberry Pi, whereas all other business rules are defined in the automations.yaml file and processed in Home Assistant.
Process Engine: The correct sequence of process steps is ensured by using automations that only trigger when certain conditions are fulfilled.
Data Service Integration: Our solution considers real-world data sensors as well as social sensors (user input) from several sources, namely the web site and via Telegram. This multi-sided input enables flexible access and high convenience for the users as well as a sophisticated scoring.
