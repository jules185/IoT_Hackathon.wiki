StayFocussed respects the following four IoT design principles:

### Manual Override
StayFocussed suggests measures and breaks. The decision to react corresponding to the suggestion obliges to students or lecturer. The students can sign up for and sign out of the Telegram Bot and therefore decide if they want to receive messages.

### Invisibility
The lecturer does not need to set up any hardware because sensor infrastructure is already in place in the rooms at HHZ. He just has to turn on the lecture interval and get suggestions. The students do not need an extra app. They can either use their existing Telegram clients or access the webpage.

### Feedback
The suggestions of the system are transparent for the lecturer by having a look at the dashboard in Home Assistant. The scoring process is explained to the students and lecturers by linking to this GitHub documentation. All interactions are logged in a log file which can be accessed on the Raspberry Pi.

### Security
Students and lecturer can currently access the web page and the dashboard only from the local wifi at HHZ. The Telegram bot can be accessed by everyone who has the link or the QR code. In further versions it would be good to connect the Telegram IDs with the sign up for a course in Relax (the moodle instance of the university). To avoid tampering with the break score, the web page limits the requests per user to one every 90 minutes and the Telegram bot accepts only one request per lecture interval.