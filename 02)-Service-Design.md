The initial idea of StayFocussed came up during a half-hourly team brainstorming. To find a solution offering with the right value for our target groups of both lecturers and students we used the Value Proposition Canvas as a method to define our service.

### Value Proposition Canvas

![Value Proposition Canvas](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/Service%20Design/VPC.png)

We identified the time between breaks as an important factor to improve concentration and learning which is often forgotten by lecturers. This is proven by several researchers, here two examples:
* Atsunori Ariga, Alejandro Lleras. Brief and rare mental 'breaks' keep you focused: Deactivation and reactivation of task goals preempt vigilance decrements. Cognition, 2011; DOI: 10.1016/j.cognition.2010.12.007
* Huffington Post. You’ve Been Taking Breaks All Wrong. Here’s How To Do It Right. http://www.huffingtonpost.com/2013/12/19/youve-been-taking-breaks-_n_4453448.html
 
Furthermore, we monitor user mood, brightness and CO2 level of the room.

### Business Model Canvas

The finished product is intended to be used at HHZ. Nevertheless, the service could be offered to other universities or companies as well. The Business Model Canvas describes what a possible business model based on the service could look like. Our Business Model Canvas explicitly focusses on HHZ.

![Business Model Canvas](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/Service%20Design/BMC.PNG)

The following BPMN diagram describes the overall business process of the MVP. “Student registrations” and the “Scoring Process” are modeled as subprocesses. Students have the ability to request a break using a web page showing a button to request a break or a Telegram Bot. Lecturers can control the system via the Home Assistant Dashboard or the Telegram Bot.

![BPMN Diagram](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/Service%20Design/BPMN.png)

### User Stories

* Lecturer can go to Home Assistant dashboard or Telegram Bot and start the lecture
* Students can register to Telegram Bot to send break requests and get notifications
* Students can request break via the Telegram Bot or the web page (the latter limits requests to one every 90 minutes)
* Lecturer can see sensor data of brightness and CO2 level, number of user inputs and StayFocussed score on a dashboard
* Lecturer receives messages via Telegram Bot about status of StayFocussed index and suggestions which measures ought to be taken
* Lecturer receives messages via Notifications on the dashboard about status of StayFocussed index and suggestions which measures ought to be taken
* Lecturer can stop lecture interval and start new lecture after break in the dashboard or via the Telegram Bot
* Students receive messages that lecture was started or stopped
* Students can unregister from lecture notifications in the Telegram Bot
* Score is calculated based upon user input, sensor input and timer
* Score is reset when lecture interval starts over
* Students are automatically unregistered every day at midnight
* User inputs and corresponding system actions are documented in a separate log file

### Scoring Logic

The centerpiece of the StayFocussed service is its scoring logic. 

Influences of brightness and CO2 concentration on the human body are well-known and subject to numerous publications and regulations. Too high CO2 concentrations result in headaches, tiredness, dizziness and lack of concentration \[[EA08](https://www.umweltbundesamt.de/sites/default/files/medien/pdfs/kohlendioxid_2008.pdf)\]. Furthermore, it was proven that a rising CO2 concentration increases the risk of contagion \[[Ha10](http://www.spiegel.de/lebenundlernen/schule/zu-viel-co2-dicke-luft-in-deutschen-klassenzimmern-a-724364.html)\]. 
Brightness on the other hand, or the lack of it, has also influences on mood, physical welfare (e.g. headaches, watery and burning eyes) and performance \[[WB04](http://www.ergo-online.de/site.aspx?url=html/ergo_online_tipps/sehbedingungen_selbst_beeinfl/welche_auswirkungen_haben_lic.htm)\]. Therefore, we defined our scoring thresholds for brightness and CO2 based on guidelines of the German Federal Ministry of Labor and Social Affairs \[[LSA14](https://www.baua.de/DE/Angebote/Rechtstexte-und-Technische-Regeln/Regelwerk/ASR/pdf/ASR-A3-4.pdf?__blob=publicationFile)\] and the German Environment Agency \[[EA08](https://www.umweltbundesamt.de/sites/default/files/medien/pdfs/kohlendioxid_2008.pdf)\].

The impact of the different input parameters is defined as follows. The Nassi-Shneiderman-Diagram depicts the scoring logic.

![Scoring Logic](https://github.com/jules185/IoT_Hackathon/blob/master/Deliverables/Documentation/Service%20Design/Scoring%20Logic.png)


**Timer**
* 1 min (+ 1 Point)

**User Input**
* Website Button Click (+ 5 Points) (Button blocked for 90 minutes)
* Telegram Bot Command (+ 5 Points) (Command blocked until lecture is restarted)

**Brightness**
* Bright: > 600 lux (+ 0 Points)
* Medium: 200 - 600 lux (+ 10 Points)
* Dark: < 200 lux (+ 20 Points)

**Air Quality (CO2)**
* Good quality: < 600 ppm (+ 0 Points)
* Medium quality: 600 - 1000 ppm (+25 Points)
* Bad quality: > 1000 ppm (+ 50 Points)

**Output (based on the score)**

A score above 100 leads to a notification on the Home Assistant Dashboard. If no measure is taken and the score continues to rise, another notification will appear at 150 points. Further suggestions, like opening the window or turning on lights are made based on the CO2 level or brightness.
Furthermore, a Philips Hue in the lecture room acts as traffic light indicator of the break score. A break score less than 50 points will result in green light, 50-100 points in yellow and scores greater than 100 will trigger red light.