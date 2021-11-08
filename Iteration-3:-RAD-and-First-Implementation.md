# RFID-Reader-Contact-Tracing

## Introduction:
### Purpose of the System:

The purpose of the program is to create a virtual classroom that allows the professors to visually see which students have signed in using their RFID cards, which then allows the professors set and view if other students may have been contacted with a student with COVID. Additionally, this software can also act as an attendance monitor but the main focus is the COVID contact tracing.  

### Scope of the system:

While the purpose of the system is for ASU classrooms and their layout. It is possible to use this program for other classroom layouts and other potential diseases that might occur in a classroom. Keep in mind, this software is not made for large classrooms (About 50 students). This software is primary built for classrooms half that size (25 students).

### Objectives and success criteria of the project:

The main goal for the project is have a tool for professors to use to visually see their student's COVID status. If the tool is too complicated for professors to use, too much of a hassle to use, or is slow and unoptimized. The program needs revising and editing to fit those requirements. 

### Definitions, acronyms, and abbreviations:

ASU = Angelo State University 

COVID = A short name for the virus SARS-CoV-2

RFID - [Radio Frequency Identification](https://www.fda.gov/radiation-emitting-products/electromagnetic-compatibility-emc/radio-frequency-identification-rfid)

More info about COVID [here](https://www.cdc.gov/coronavirus/2019-ncov/your-health/about-covid-19/basics-covid-19.html)
### References:

[SQLITE Documation](https://www.sqlite.org/docs.html)

[SQLITE W/Python](https://docs.python.org/3/library/sqlite3.html)

[Python Tkinter](https://docs.python.org/3/library/tk.html)

[Potential RFID-Libary](https://github.com/pimylifeup/MFRC522-python)

### Overview:

***



## Current System:

Currently, the system is local application that allows professors to login and create a classroom. Currently, we need to connect the actual SQLite database and developed the UI to be more user friendly. However, the programs is quick and responsive. 


***
## Proposed System:

### Overview: 

Our application/system/project is about creating a device that allows students and professors to check-in or log in via a RFID card. This allows an almost touch-less method of checking in and convenience to both login and check-in to the classroom. The system will then output to a screen and display a message saying either the student has checked in, or has to contact the professor about being potentially exposed to COVID. There is no other student interaction other then scanning their RFID card and viewing the screen. As for the professor, the professor will get additionally abilities to create classrooms, edit classrooms, view their students information regarding their COVID risk, and even edit their students information. We are currently discussing about even accessing the application online. However, the design is to create simple and low-cost option for professors for each classroom.

### Functional requirements:

   For Students:

   * Have each student have personal card.
   * Have their RFID be the method of checking-in into a classroom.
   * Have a output that displays their check-in or their warning.

   For Professor:

   * Each professor should have a card.
   * Their card allows them to have admin privileges 
   * Admin privileges include:
      > Edit Classrooms
      > Create Classrooms
      > Edit/Add Students
      > View COVID Status and Condition for Students
   

### Non functional requirements:

   #### a. Usability

   We believe the application can achieve a set standard that accomplishes what it's intended to do without being too much a hassle to learn or even use. This includes not waiting for any process that may be tedious for users and creating a error free environment. 

   #### b. Reliability

   While our goal, just like many developers, is to create application that produces no errors. We want our system to be error free. This allows our system to allow expansion of ideas and additionally features people might suggest as the program gets used.

   #### c. Performance
   
   Our program is designed and is created to run on a Raspberry Pi with a RFID Module. Additionally, since the program isn't a web based application, the speed of the program completely relies on the raw performance of the pi. This includes the location of the system and if the computer is a newer model or older. 

   #### d. Supportability

While the program may be able to run on both Windows and Mac machine. The purpose of the system to be resource-lite for the system to be placed independently on Raspberry Pi 4's. Additionally, it also requires the machine to have a method of reading a RFID tag which is not built in in any machine and has to be wired separately. 

   #### e. Implementation

   The system should be used in classrooms where the professor sits/stand on one side of the room. Additionally, the software is built for small to medium sized classrooms and not for larger (50+ students) or even huge lecture halls. However, it is possible to obtain a classroom that size. 

   #### f. Interface

   The interface is mainly for the professors that have the ability to edit create the classrooms and students for their needs. As for the students, only a screen will display for their check-in or their message displaying a warning to talk to the professor. 

   #### h. Legal

   This software is open-source and can be freely used in any way other users might potentially want to use this software. This software is just a education project idea that became a idea base from a specialized scenario based from our previous work history. 

***


### System Models
   
   #### a. Use case model
   ![Use case diagram](https://github.com/IgnacioFlores1500/RFID-Project/blob/b7b9b77d8e80ae1bb6bd4c671524332253e84f17/Wiki3/Iteration%203%20Use%20Case.drawio.png)
   #### b. Object model
![Object Model](https://github.com/IgnacioFlores1500/RFID-Project/blob/436818b55eb51766d720dd9fb2fb8d322c47d254/Wiki3/Iteration%203%20object%20model.drawio.png)
  
   #### c. Updated Database Design
![Database] (https://github.com/IgnacioFlores1500/RFID-Project/blob/a6bdf08f582ad6a42809860810200d998cc107d4/Wiki3/Updated%20Database%20Design.jpg)

   #### d. User interface—navigational paths and screen mock-ups
![UI Sketch](https://github.com/IgnacioFlores1500/RFID-Project/blob/47ca412c370eb41c2d0b5702e89e8c11172450b2/Wiki3/Iteration3_UISketcch.png)




