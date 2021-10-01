# RFID-Reader

[comment]: <> (How to write Comment template)
[comment]: <> ()

DELETE LATER:
Stuff to add before the deadline 9-27-2021
https://github.com/edogdu/software-engineering-course/wiki/Iteration-1:-Requirements

## Team Members:

*  Brayden Payne
*  Ignacio Flores
*  JohnPaul Flores




## Vision Statement:

We want to develop a system that allows to contact trace and keep track of cases of covid in classrooms via RFID cards/tags that students use. This method of tracking allows contact tracing of students who come down with covid and allows easy access for professors or faculty to view such data that might involve covid cases. Additionally, this software should be portable and allows expansion via having the software be able to use with a raspberry Pi and an RFID reader connected to it. 




## Feature List:

* Allows students to easily check-in for a class or room with an RFID card
* Shows a student they have successfully check-in a class or if they need to view the professor
* Allows a Faculty/Admin to access students attendance records
* Easily allow faculty/Admin to edit and adjust people conditions via the GUI
* Able to add/remove students from the class roster if necessary. 
* Easily recognizable if a student was located near a covid patient


## UML Use Case Diagram:

![RFID UML Drawing](https://github.com/IgnacioFlores1500/RFID-Project/blob/a680d53c48963758ccb75ccddf93cbc50e7fb70a/Wiki1/RFID%20Scanner%20UML.drawio.png)

[RFID Function Diagram](https://drive.google.com/file/d/1M57q5BjpjWJ0GW1lnSpa3Jk4azFgopIY/view?usp=sharing)





## UI Sketches:
![GUI Sketch](https://github.com/IgnacioFlores1500/RFID-Project/blob/dee7adcbab5b6a1a32190d522641d0ad4f925dbf/Wiki1/classroomViewForGUI.png)



## Key use-cases:

![Key-Uses](https://github.com/IgnacioFlores1500/RFID-Project/blob/a680d53c48963758ccb75ccddf93cbc50e7fb70a/Wiki1/Key%20Use%20Diagram.jpg)

[Key Use Diagram](https://drive.google.com/file/d/1fxCN2mkZpVNQxEpD10d4qBxaEkH8ueb3/view?usp=sharing)

## Architecture:

#### Software:
Main software tools of our program includes Python for it's easy to write language. SQLite to maintain all our records and information we might need for students. Tkinter is going to be our method of displaying and creating a GUI for both the students and the other conditions/modifiers students might have. 

#### Hardware
Additionally, our project includes a hardware requirement and design as it requires the use of a RFID reader which is going to read the card the students or faculty have. As well, to allow portability and ease to reproduce over multiple classrooms. The program will be able to put on a raspberry pi as our program shouldn't require heavy processing power and allows the attachment of a RFID reader.






[comment]: <> (There are three main parts of the software One is the ability to look at GUI and see if a student is present and if faculty edit and view infomation about the student such as covid contac) 

