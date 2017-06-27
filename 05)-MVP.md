The minimum viable product designed during the course of the two day hackathon consists of a student webpage, a Telegram bot, a lecturer dashboard and an output in the fashion of a traffic light signaling the current status of the break score.

![Overview StayFocussed](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/MVP/Overview%20StayFocussed.png)


**Webpage**

The webpage is hosted on the Raspberry Pi and is reachable via the URL of the Raspberry. Here the students have the possibility to click the “Request Break” button every 90 minutes.

![Webpage Button](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/MVP/ButtonPage.png)
![Webpage Button Pressed](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/MVP/ButtonPressedPage.png)

The page is accessible via every device running a browser.

![Webpage Button Mobile](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/MVP/ButtonPage_Mobile.png)
![Webpage Button Pressed Mobile](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/MVP/ButtonPressedPage_Mobile.png)


**Telegram StayFocussed Bot**

The StayFocussed bot (https://telegram.me/stayfocussed_bot) can be used from the Telegram Messenger, which is available for mobile and PC. When the bot is accessed for the first time, the students or lecturers have to click /start in order to activate the bot such that it is allowed to send messages to the user. A welcome message explains the available bot commands which are for students:
    
    /register - Sign up for recent lecture
    /break - Request a break (is allowed every 90 minutes)
    /unregister - Unregister from recent lecture and messages

When students are registered they receive messages when the lecture starts and stops as well as when scoring thresholds are crossed.

The lecturer can use two additional functions:
    
    /start_lecture - Starts a new lecture interval
    /stop_lecture - Stops the lecture interval
    
This is what the commands look like in the Telegram app:

![Telegram Bot Start](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/MVP/TelegramBot_Start.png)
![Bot Commands](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/MVP/TelegramBot_Command.png)
![Bot Conversation](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/MVP/Bot_Conversation_3.png)

The bot is responsive, every time it receives a command it sends a response to the requester:

![Bot Conversation](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/MVP/Bot_Conversation_1.png)
![Bot Conversation](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/MVP/Bot_Conversation_8.png)
![Bot Conversation](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/MVP/Bot_Conversation_9.png)
![Bot Conversation](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/MVP/Bot_Conversation_5.png)

The bot can also respond to prohibited or unknown messages: 

![Bot Conversation](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/MVP/Bot_Conversation_6.png)
![Bot Conversation](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/MVP/Bot_Conversation_7.png)
![Bot Conversation](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/MVP/Bot_Conversation_2.png)

This is what a typical student interaction with the bot could look like:

![Bot Conversation](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/MVP/Student_Interaction_Bot.png)


**Lecturer Dashboard**

The lecturer dashboard was created in Home Assistant using available components, the configuration file and the python script for coordinating the interaction between the bot and the dashboard.

![Lecturer Dashboard StayFocussed Inactive](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/MVP/Lecturer_Dashboard1.png)
![Lecturer Dashboard Active](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/MVP/Lecturer_Dashboard2.png)


The dashboard consists of the following items:
* Brightness sensor in lux
* CO2 ratio in parts per million
* Break switch: activate and deactivate Hue light and see its color status (red, yellow, green)
* Lecture switch: start and stop the lecture
* Timer: shows the time since the lecture started
* Break score in points (for calculation see Nassi-Shneiderman Diagram)
* Break Request Count: Number of breaks requested via bot or web page since the lecture started


If the break score gets too high a notification is shown on the dashboard:

![Notification](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/MVP/Notification.png)

These notifications are also available for too high CO2 levels and when it is too dark in the room.

**Philips Hue**

The Philips Hue acts as a status light for the overall break score. The light is green when the score is below 50, yellow as long as the score is between 50 and 100 and red when the score is above 100.