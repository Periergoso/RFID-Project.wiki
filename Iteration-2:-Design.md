# RFID-Reader-Contact-Tracing

[comment]: <> (How to write Comment template)
[comment]: <> (NOTE: I did just copy an paste our wiki page. We need to edit and revise for this iteration - Iggy)



## Team Members:
###  Team Name: FFP (Acronym for members last names [Flores, Flores, Payne])

*  Brayden Payne
*  Ignacio Flores
*  JohnPaul Flores




## Vision Statement:

We want to develop a system that allows to contact trace and keep track of cases of covid in classrooms via RFID cards/tags that students use. This method of tracking allows contact tracing of students who come down with covid and allows easy access for professors or faculty to view such data that might involve covid cases. Additionally, this software should be portable and allows expansion via having the software be able to use with a raspberry Pi and an RFID reader connected to it. 




## Feature List:

* (Student) Allows students to easily check-in for a class or room with an RFID card
* (Student) Shows a student they have successfully check-in a class or if they need to view the professor
* (Professor) Allows a professor to access students attendance records
* (Professor) Easily allow Professor to edit and adjust people conditions via the GUI
* (Professor) Able to add/remove students from the class roster if necessary. 
* (Student) Easily recognizable if a student was located near a COVID patient


## UML Use Case Diagram:
![Use case diagram](https://github.com/IgnacioFlores1500/RFID-Project/blob/3561dc25c0604581708754338bd4ba34c801b8c1/Wiki1/RFID%20Scanner%20UML.drawio.png)








## Key use-cases:
Sequence UML for changing the Classroom Status:

![Change Classroom Status Sequence UML](https://github.com/IgnacioFlores1500/RFID-Project/blob/cba0f2a44e167d524c0e410324bf1b0181732f4a/wiki2/RFID%20Change%20Classroom%20Sequence%20UML.drawio.png)

Sequence UML for viewing the Classroom Status:

![View Classroom Sequence UML](https://github.com/IgnacioFlores1500/RFID-Project/blob/d13ea5e6f5491605f5e0ef7ef530427b9423e46d/wiki2/RFID%20view%20classroom%20sequence%20UML.drawio%20(1).png)

## Architecture:
Our Main Stack includes:Python, SQLite, TKinter, Raspberry OS.

## Software:
For our main programming language of choice, we choose Python. This allows flexibility and ease of access for any road blocks. Additionally, we are using the SQLite library built in Python for our database needs. This includes storing student data, COVID information, and other information necessary. Lastly, for our method of displaying data and any necessary information we are using another Python library called TKinter which is a GUI library that allows to easily display any information for the Users.

#### Hardware:
Additionally, our project includes a hardware requirement and design as it requires the use of a RFID reader which is going to read the card the students or faculty have. As well, to allow portability and ease to reproduce over multiple classrooms. The program will be able to put on a raspberry pi as our program shouldn't require heavy processing power and allows the attachment of a RFID reader.

![Architecture](https://github.com/IgnacioFlores1500/RFID-Project/blob/ab1775d578557d7015b9804be14b0bcc347c76e9/wiki2/Architecture.drawio.png)


## UML Class Diagrams:
![Class Diagram](https://github.com/IgnacioFlores1500/RFID-Project/blob/12e07567267caae887ab6f89c504fe76f1772ffa/wiki2/RFID%20Class%20Diagram.jpg)

## UML Data Base Diagram:
![DATABASE](https://github.com/IgnacioFlores1500/RFID-Project/blob/9bb481910c436b4088236f8eb90e12c902bed252/wiki2/1.12.drawio.png)
## Initial code:

Initial code is mainly the database code and testing with SQLITE.
There is also initial GUI code for the application, but is only a start.

* [Prototype Database Code](https://github.com/IgnacioFlores1500/RFID-Project/blob/main/SQLite/testSQLIte.py)

 If you click the link above, the code is a first test and experimenting with sqlite database. This includes setting up the initial table and creating functions that allows the programmer to obtain data from the table.

* [Initial GUI Code](https://github.com/IgnacioFlores1500/RFID-Project/blob/main/RFID-UI/scannerUI.py)

 Starting code creates application that contains a username and password section for the user to input data.

[comment]: <> (There are three main parts of the software One is the ability to look at GUI and see if a student is present and if faculty edit and view infomation about the student such as covid contac) 
