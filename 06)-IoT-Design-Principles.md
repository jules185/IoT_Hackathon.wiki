StayFocussed respects the following four IoT design principles:

### Manual Override:
StayFocussed suggests measures and breaks. The decision to react corresponding to the suggestion obliges to students or lecturer. The students can sign up and sign out on the Telegram Bot and therefore decide if they want to receive messages.

### Invisibility: 
The lecturer doesn't need to setup any hardware, because sensor infrastructure is already spread in the rooms of HHZ. He just has to turn on the lecture interval and gets suggestions. The students do not need an extra app. They just can use their existing Telegram clients.

### Feedback: 
The suggestions of the system are transparent for the lecturer, by having a look on the dashboard in home assistant. The scoring process is explained to the students and lecturers by linking to this GitHub documentation. All user interactions are logged in a log file which can be accessed on the Raspberry Pi.

### Security: 
Student and lecturer can access the web page and the dashboard currently only from the local wifi at HHZ. The telegram bot can be accessed by everyone who knows the link and the QR code. In further versions it would be good to connect the Telegram IDs with the sign up for a course in Relax (the moodle instance of the university). To avoid tampering with the break score, the web page limits the requests per user to one every 90 minutes and the telegram bot accepts only one request per lecture interval.

### IoT Platform Functionality
Our solution matches the typical architecture of an IoT Platform.
Core Elements of an IoT Platform are 
**Device Management:** Home Assistant is the central node for all involved devices. All sensors and the Philips Hue are integrated directly, while mobiles of students and lecturers are integrated via the Home Assistant REST API and the Telegram / Web site frontend. New devices can easily be integrated.
**Business Rules:** The business rules of our IoT solution are split into Telegram-related rules (like reacting to user commands received by the Telegram bot) and other logic. Telegram-related rules are handled in a Python script that runs on the Raspberry Pi, whereas all other business rules are defined in the automations.yaml file and processed in Home Assistant.
**Process Engine:** The correct sequence of process steps is ensured by using automations that only trigger when certain conditions are fulfilled.
**Data Service Integration:** Our solution considers real-world data sensors as well as social sensors (user input) from several sources, namely the web site and via Telegram. This multi-sided input enables flexible access and high convenience for the users as well as a sophisticated scoring.
