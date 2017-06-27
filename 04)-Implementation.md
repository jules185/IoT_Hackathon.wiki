# Implementation Steps

## Prerequisites

1. Copied original files as backup to GIT
2. Copied original files as working base to GIT
3. Installed WinSCP (Windows) for FTP Access and PuTTY for Raspberry Pi configuration

	FTP Access: Username: pi, Password: raspberry

>**Issue:** The initial pi user had no write rights on the pi. This was solved through a customization of the user rights by the root user. Another rights adjustment was necessary when we tried to execute a python script on the server.
 
## Home Assistant Configuration
 
#### 1. Overview of project-relevant Home Assistant configuration files
* **configuration.yaml**: Main configuration file, contains general information as well as integrated components and links to the files that define customizations, groups, automations and sensors
* **customized.yaml**: Definition of display names for certain entities
* **groups.yaml**: Grouping of sensors and further groups, definition of what is shown on the dashboard
* **sensors.yaml**: Integration of sensors, definition of individual templates (Note: as the scoring logic is implemented using templates, it can also be found in the sensors.yaml file)
* **automations.yaml**: Implementation of automated actions (e.g. notifications)

#### 2. Define necessary sensors in sensors.yaml and configuration.yaml
* Air quality (mysensors in configuration.yaml)
* Brightness (mysensors in configuration.yaml)
* Timer (template in sensors.yaml)
* Break score (template in sensors.yaml)
* Break request count (template in sensors.yaml)

#### 3. Define new tab in groups.yaml for StayFocussed with cards for sensors and a lecture monitor
```
lecturemonitor:
    name: Lecture status
    entities:
	- input_boolean.stopwatch
	- sensor.stopwatch
	- sensor.breakscore
	- sensor.breakrequestcount
```
![Lecture monitor group](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/Implementation/lecturemonitor_group.png?raw=true)

#### 4. Implement break request recognition

Break requests are possible via Telegram bot and via a website. To track both sources, a “breakrequest” dummy switch in Home Assistant is used that can be toggled by sending a service request to the Home Assistant REST-API. This switch is hidden, so it cannot be toggled directly via Home Assistant. In case of the website input, the toggling is done with a button with underlying AJAX in Javascript:
```javascript
$.ajax({
    type: "POST",
    url: "http://192.168.1.135:8123/api/services/input_boolean/toggle",
    data: "{\"entity_id\": \"input_boolean.breakrequest\"}"
});	
```
In case of the telegram bot, a python script is triggered that sends the request.
We defined a statistics sensor in Home Assistant that keeps track of the “breakrequest” dummy switch and can output the count of toggles for this switch.
 
>**Issue:** The statistics sensor (which is responsible for the break request count) has to be set to 0 after the end of a lecture interval. Unfortunately, overwriting the count value only works temporarily and the old count value will be reloaded after the breakrequest switch is toggled again.
 
>**Solution:** To ensure that the statistic sensor is permanently reset, we created an automation that restarts Home Assistant after the end of a lecture interval.
 

#### 5. Make sure that users can only send one break request per lecture period

**Website:** The button “Request Break” is disabled after clicking. A countdown shows when the next break can be requested (after 90 minutes). Using “localStorage” prevents a simple bypassing of this measure by refreshing.

**Telegram Bot Script:** The UserID of every user sending a break request is stored in an array. Every time a new request arrives, the ID is compared with the already stored IDs. Only requests by users who have not yet been stored are processed.


#### 6. Calculation of the break score

The break score is calculated in Home Assistant ad hoc by checking different factors, namely time in minutes, received break requests and the quality of air and light, and adding the corresponding points to the score. The calculation takes place in a value template in sensors.yaml and uses JINJA2 logic expressions.


#### 7. Notifications

**Home Assistant:** Notifications are published to the Home Assistant dashboard at 192.168.1.135:8123 using the built-in notify component of Home Assistant. The user is presented a panel which contains information on call to actions and recommendations. Notifications are sent based on the priorly defined thresholds for the break score.

**Telegram Bot Script:** The script checks the current values of the break score as well as the air quality and brightness sensors. If one of these values exceeds the defined limits (see “Scoring Metrics”) the script sends a corresponding update to the bot which will trigger the appropriate message to be sent to all users.
>**Remark:** Though far from ideal, the approach of pulling the current status from Home Assistent every iteration (every 10-15 seconds) was necessary as Home Assistant proved unable to send a notification to a Telegram Bot (only to a single user with a distinct user id) and the time remaining in the hackathon was insufficient for implementing a MQTT-based approach.


#### 8. Philips Hue

The current condition is also visualized based on different colors with help of a Philips Hue lamp. The lamp is integrated into the Home Assistant landscape using a given API. Color changes are defined in the automations.yaml, where a break score of
```
0 - 50 equals to green,
50 - 100 equals to orange and
> 100 equals to red.
```
## Website
We have implemented a website which can be used by students to actively request breaks. The website was programmed using HTML, CSS (Skeleton framework) and JS. It is intended to allow human input in addition to real-world data (sensor data) since cognitive performance is also affected by individual regenerative capacity. The website is hosted using an Apache2 Web Server on the Raspberry Pi. It is the same Raspberry Pi which runs the Home Assistant instance. The website is available at: 192.168.1.135.80.

In order to avoid any misuse of the break request functionality, we have implemented a blocking mechanism which only allows break requests every 90 minutes.

## Telegram Bot
1. Created new bot via @BotFather in Telegram
2. Defined name (StayFocussed), username (@stayfocussed_bot) and description
3. Bot offers different commands, respective actions are implemented in a Python script
* /break: requests a break (complement to the button on the Website)
* /register: registers user as a student (needed to receive messages from the bot)
* /unregister: unregisters student (will no longer receive messages)
* /start_lecture: starts the lecture via remotely toggling the respective button in Home Assistant (can only be used by professors)
* /stop_lecture: stops the lecture via remotely toggling the respective button in Home Assistant (can only be used by professors)

>**Remark:** for a more detailed description of the functionality of and logic behind the Bot, see section “Telegram Bot Script”

## Telegram Bot Script
### 1. General Info

The Telegram Bot @stayfocussed_bot is powered by the Python script “TelegramBotSkript.py”. The script runs on the Raspberry Pi. Ideally, it should be run whenever the Pi is up and running (executed at boot). As long as the script is not running, commands can be sent to the bot, but it will not react in any way. When the script is started, the bot will process all updates sent to the bot within the last 24 hours. This limitation is due to the fact that Telegram does not keep the updates longer than that. It is recommended not to spam the bot, as it will reply to every single message received once running.

The Bot will only react usefully to the five commands specified in the section “Telegram Bot” as well as to status changes it detects in Home Assistant. Any other messages a user sends to the bot will result in the message “invalid input. please use one of the commands found under /”. This was chosen so that spamming and non-bot related messages will be discouraged as the user will likely get bored with receiving the same response every time.

### 2. Script Logic

#### Design Principles

Authorization: Users are distinguished into professors and students. Both can request breaks, but only professors can start and end the lectures while only students can register and unregister as such.

Break Requests: Only one request per user per part of the lecture (function will be unavailable until after next break), user must be known to bot.

Start/stop lecture: Only professors can start or stop the lecture.

Register/unregister: Students must register as a student if they want to request breaks and receive notifications. If they do not wish to receive further notifications, they will need to unregister.

Notifications: Only one notification will be sent to alert the professor and students about worsening conditions upon the corresponding value crossing the threshold. This was chosen to avoid too frequent interruptions of the lecture.

#### Detailed Description

The Script runs in an infinite loop. Each loop contains two steps. First, messages from users via Telegram are handled. Second, the current status in Home Assistant is checked and any changes compared to the last check are handled. Whenever any message to the users is triggered by an action or status change, a log entry is also created in the “TelegramBot.log” file.

**User Input via Telegram**

The script regularly pulls updates from Telegram. Updates in this case include all messages sent to the StayFocussed Bot since the last message handled by the script.

If there are updates to be processed, the script will call a function “handle_updates” which will execute a series of steps for each of the updates in turn.

First, the text of the message is extracted along with the chat id and user id associated with the message. The chat id identifies a specific chat which the bot can reply to while the user id identifies the person, i.e. the Telegram account, that sent the message. Then it will react based on the text of the message it received.

If the Bot receives the command “/break”, it will check whether or not the requesting user has already requested a break previously. A “break_requests” list is kept in which the script stores the user ids of every user that requests a break. If the user has previously requested a break, they will receive a message that they cannot request a break again. If the user has not previously requested a break, it is checked whether or not the user is registered. If the user is known to the script (their user id is either in the professors or students list), their break request will be passed on to Home Assistant where the corresponding button is toggled and the request thus registered. The user will get a message confirming their break request and their id will be added to the “break_requests” list such that they will be unable to request another break until the next part of the lecture. If an unknown user tries to request a break, they will be asked to sign up as a student first so that they can then receive notifications sent out to the entire group. A break request will be impossible until registered.

If a “/start_lecture” or “/stop_lecture” command is received, it is checked whether the user id from which the message originated is listed as a professor. If the user is a professor, the state of the Home Assistant Lecture Button is set accordingly to “on” or “off”. If the state is switched to “off”, meaning the lecture is stopped, all user ids will be removed from the “break_requests” list so that everyone can request a break again during the next part of the lecture. Also, the notification variables are reset so that notifications will be sent out if the thresholds are crossed again later on. (Note: a message is not sent out yet. One will be sent when the actual change in Home Assistant is detected by the script later on). If the requesting user is not a professor, however, they will receive a message stating they are not authorized to change the lecture status.

If a “/register” or “/unregister” command is received, it is checked whether the user sending the command is already in the students list. If they are known as a student, depending on their input, they will receive a message that they are already registered or they will be removed from the students list and receive an according message. If the user trying to (un)register is a professor, they will receive a message stating they cannot (un)register as a student. If the user is neither listed as a professor nor as a student, they will be registered in the students list and receive a confirmation message or, respectively, receive a message saying they cannot unregister as they are not registered in the first place.
If a message is received which contains none of the aforementioned commands, a message will be sent to the user, stating that an invalid input was given and referring to the commands for further communication.

**Home Assistant Changes**

After any user inputs via Telegram have been handled, the script checks for changes in Home Assistant. It first checks whether the lecture status has changed. If the status differs from the last status recorded by the script, an update is sent to the Telegram bot to be processed during the next round of message handling which contains the information that the lecture button was toggled in Home Assistant. The update will at that time cause the script to check whether the lecture button was set to “on” or “off” and send the corresponding message that the lecture was started or stopped, respectively.

Next, it is checked whether any scores have crossed their thresholds. It is checked whether the break score is below 100 points, the brightness exceeds 200 lux or the air quality is below 900 ppm. If that is the case, nothing happens. Otherwise, it is checked whether the limit had already been exceeded previously. If it had, a message has already been sent and again, nothing happens. If the limit is exceeded for the first time since the lecture was started, however, an update is sent to the Telegram bot to be processed during the next round of message handling that contains the information that the respective value has crossed the threshold. Depending on which threshold was crossed, a message will be sent out to all users that a break should be taken, the lights should be turned on or the windows opened.

**Error Handling**

There is a try-except clause encapsulating the part which checks for Home Assistant changes as well as the one which handles the Telegram updates and in the course of that might need to communicate with Home Assistant. This is due to the fact that in order to permanently reset sensor data (more precisely, the break request counter), Home Assistant unfortunately needs to be rebooted every time the lecture is turned off via the respective Home Assistant button. Exception handling is thus necessary to prevent the script from running into an error when Home Assistant is not available and thus does not respond.

>**Remark** also see code (incl. explanatory comments in the TelegramBotSkript.py in our Git Repo at https://github.com/jules185/IoT_Hackathon/tree/master/Deliverables/Telegram-Integration)

**Logfile**

The log file “TelegramBot.log” mentioned in the script description logs all relevant activities in order to improve transparency. Every time the lecture is started or stopped, a student registers or unregisters, a break is requested or a notification sent out due to crossed thresholds, a new entry is created. The logs are entered with an INFO status, meaning they are non-critical information. The date and time of the entry is written into the log file with a short description of the action in the system which was logged. This provides the rudimentary capability to retrace in what state the system was at a given point in time. The level of detail of each log entry could in a next step be improved by adding more details such as the user triggering the action in order to further increase the transparency.