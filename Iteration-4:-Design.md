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


## Current Software Architecture:

Currently, the system is local application that allows professors to login and create a classroom. Currently, we need to connect the actual SQLite database and developed the UI to be more user friendly. However, the programs is quick and responsive.  *NEEDS TO BE EDITED*

## Proposed Software Architecture:



### Overview: 

Our application/system/project is about creating a device that allows students and professors to check-in or log in via a RFID card. This allows an almost touch-less method of checking in and convenience to both login and check-in to the classroom. The system will then output to a screen and display a message saying either the student has checked in, or has to contact the professor about being potentially exposed to COVID. There is no other student interaction other then scanning their RFID card and viewing the screen. As for the professor, the professor will get additionally abilities to create classrooms, edit classrooms, view their students information regarding their COVID risk, and even edit their students information. We are currently discussing about even accessing the application online. However, the design is to create simple and low-cost option for professors for each classroom.

### Subsystem decomposition:
![Subsystem Decomposition ](https://github.com/IgnacioFlores1500/RFID-Project/blob/931f2268d6b27a310642407f9edf8f7f0d3f6789/Wiki%204/Subsystem%20Decompisition.drawio.png)

### Hardware/software mapping:
![Hardware/software Mapping](https://github.com/IgnacioFlores1500/RFID-Project/blob/931f2268d6b27a310642407f9edf8f7f0d3f6789/Wiki%204/Hardware_software%20mapping.drawio.png)

### Persistent data management:

Using SQLITE as our Database for the project.

This is nearly a fully finalized database Entity Relationship diagram.

![database](https://github.com/IgnacioFlores1500/RFID-Project/blob/70b269b476ce685c7d01606b9a7ca7460c97fb83/Wiki%204/Good%20Final%20Draft.jpg)

### Access control and security:
![Access control and security](https://github.com/IgnacioFlores1500/RFID-Project/blob/931f2268d6b27a310642407f9edf8f7f0d3f6789/Wiki%204/Access%20control%20and%20Security.drawio.png)

### Global software control:


### Boundary conditions:


## Subsystem services:
![Sub System Diagram](https://github.com/IgnacioFlores1500/RFID-Project/blob/ad961b77273613628376515c407fc2d3829dc8d9/Wiki%204/Class%20Diagram.drawio.png)

## Appendix. Project Plan:
![Project Plan](https://github.com/IgnacioFlores1500/RFID-Project/blob/e0223f6530b99f0319ae335d70e6aa70aad49b13/Wiki%204/TimeLine.drawio.png)

### Reference of SDD:

* [SDD Explanation](https://www.cs.fsu.edu/~lacher/courses/COP3331/sdd.html)