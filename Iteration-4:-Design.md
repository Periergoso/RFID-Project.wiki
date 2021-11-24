# RFID-Reader-Contact-Tracing

## Introduction:

   [Ignacio Flores](https://github.com/IgnacioFlores1500) - Backend Focus

   [JohnPaul Flores](https://github.com/Fjohnpaul) - Frontend Focus

### Purpose of the System:

The purpose of the program is to create a virtual classroom that allows the professors to visually see which students have signed in using their RFID cards, which then allows the professors set and view if other students may have been contacted with a student with COVID. Additionally, this software can also act as an attendance monitor but the main focus is the COVID contact tracing.  

### Scope of the system:

While the purpose of the system is for ASU classrooms and their layout. It is possible to use this program for other classroom layouts and other potential diseases that might occur in a classroom. Keep in mind, this software is not made for large classrooms (About 50 students). This software is primary built for classrooms half that size (25 students).

### Objectives and success criteria of the project:

The main goal for the project is have a tool for professors to use to visually see their student's COVID status. If the tool is too complicated for professors to use, too much of a hassle to use, or is slow and optimized. The program needs revising and editing to fit those requirements. 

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
Many tracking systems exist using cards associated with ID's (ASU currently has a system implemented as such). However, because of recent events around the year of 2021, There has been a new need of tracking for COVID positive students. Currently, as students, we are able to complete wellness checks for the status of our health and if the screening determines we are COVID Positive, It must be done by hand to contact trace everyone we have come in contact with. Because of our system, we are the only ones who keep track of who has entered a classroom, where they have sat, and who they have sat next to (exposing them to the COVID Virus


## Current Software Architecture:

The system is a local system composed of the subsystems: A user Interface, An MRC5222 RFID module, and a local database using SQLite. The system allows any user to swipe an RFID Card with an ID that is connected to their data. If the User is a professor, or a system admin then more will be available to the User Interface. From there the User can see: Classrooms, Students, The health status of the classroom and its students/users, and editing priveleges of the classroom and any student of the classroom. Finally New Users will be able to be created if An admin is scanned.

## Proposed Software Architecture:



### Overview: 

Our application/system/project is about creating a device that allows students and professors to check-in or log in via an RFID card. This allows an almost touch-less method of checking in and convenience to both login and check-in to the classroom. The system will then output to a screen and display a message saying either the student has checked in, or has to contact the professor about being potentially exposed to COVID. There is no other student interaction other than scanning their RFID card and viewing the screen. As for the professor, the professor will get additional abilities to create classrooms, edit classrooms, view their students' information regarding their COVID risk, and even edit their students' information. We are currently discussing about even accessing the application online. However, the design is to create a simple and low-cost option for professors for each classroom.

### Subsystem decomposition:
![Subsystem Decomposition ](https://github.com/IgnacioFlores1500/RFID-Project/blob/931f2268d6b27a310642407f9edf8f7f0d3f6789/Wiki%204/Subsystem%20Decompisition.drawio.png)

### Hardware/software mapping:
![Hardware/software Mapping](https://github.com/IgnacioFlores1500/RFID-Project/blob/931f2268d6b27a310642407f9edf8f7f0d3f6789/Wiki%204/Hardware_software%20mapping.drawio.png)

### Persistent data management:

Using SQLITE as our Database for the project.

This is nearly a fully finalized database Entity-Relationship diagram.

![database](https://github.com/IgnacioFlores1500/RFID-Project/blob/70b269b476ce685c7d01606b9a7ca7460c97fb83/Wiki%204/Good%20Final%20Draft.jpg)

### Access control and security:
![Access control and security](https://github.com/IgnacioFlores1500/RFID-Project/blob/931f2268d6b27a310642407f9edf8f7f0d3f6789/Wiki%204/Access%20control%20and%20Security.drawio.png)

### Global software control:

There is no global control. Our system doesn't even implement any sort of internet capabilities either. While the ability to have a database online is possible. For release,  we are looking for a local approach as it creates simplicity and allows high-level security as no person can't be allowed to edit the data without being a professor or being able to sneakily edit the program physically. 

### Boundary conditions:

During a school weekday, the program will constantly run and wait for user input. As it's waiting it will associate the closest course time as its main active course. This method allows the program to automatically check for the next class, however, it also might cause some errors with certain users logging in to the wrong class.

After scanning the card one of two processes will happen: 
1. The user is a student and the screen will display their check-in process. However, if their info gets updated with covid, it might give them a different message upon checking-in.

2. The professor will have more options as they will get an interactable screen with options to both edit and create classrooms, students, and other users. It will also allow reading data from past class days.

## Subsystem services:
![Sub System Diagram](https://github.com/IgnacioFlores1500/RFID-Project/blob/ad961b77273613628376515c407fc2d3829dc8d9/Wiki%204/Class%20Diagram.drawio.png)

![Another subSystem pic](https://github.com/IgnacioFlores1500/RFID-Project/blob/a572dbdd7b794c4fd0e448c95d64609021f4b86a/Wiki%204/subSystem%20Serivce%20diamgram.drawio.png)

## Appendix. Project Plan:
![Project Plan](https://github.com/IgnacioFlores1500/RFID-Project/blob/e0223f6530b99f0319ae335d70e6aa70aad49b13/Wiki%204/TimeLine.drawio.png)

## Glossary:

ASU = Angelo State University 

COVID = A short name for the virus SARS-CoV-2

RFID = Radio Frequency Identification

SQLITE = A built-in python relational database for the project

MRC5222 RFID = A reader that can be easily purchased and wired to raspberry pi for RFID related projects

Raspberry pi = A small computer that allows running small, low process programs in a small device.


### Reference of SDD:

* [SDD Explanation](https://www.cs.fsu.edu/~lacher/courses/COP3331/sdd.html)