# RFID-Project:

# Introduction:

We want to develop a system that allows to contact trace and keep track of cases of COVID in classrooms via RFID cards/tags that students use. This method of tracking allows contact tracing of students who come down with COVID and allows easy access for professors or faculty to view such data that might involve COVID cases. Additionally, this software should be portable and allows expansion via having the software be able to use with a raspberry Pi and an RFID reader connected to it.

## Important Functions:

In MainClient, you will examples of how to manually insert people and other information if the tables have errors.

 * The inputDataBase.inputBasicInfoPeople(person.class) is the most important as it's what is required to signin. - Ignacio Wrote this
 
 * Additionally, for more functions of how to input/delete/return/and Update the database manually. Look at the dataBaseCode.py file as it has multiple classes of functions of certain purposes. - Wrote by Ignacio 

* GUICode.py will have most of the front-end and connecting pieces of the program. While some are wrote by Ignacio, most of the code is in charge of JohnPaul. 

* Most Noteable is the create_class function as it creates the design for the classroom design.
 
* As well as destroyAllPossibleAdminFields_Buttons() function which destroys all potential buttons. - Both functions are wrote initially by JohnPaul

  


# HardWare:

## RaspberryPi Components:

### Required
* RaspberryPi
* Mico SD Card
* Power Supply
* RC522 RFID Reader
* BreadBoard
* Wire
* (Either Buit-in Wifi) or (WIFI dongle)

### Optional:
* Case for the Pi


### Wiring:

For more information. Click [Here](https://pimylifeup.com/raspberry-pi-rfid-rc522/)

![wireing](https://github.com/IgnacioFlores1500/RFID-Project/blob/82202ddadf9153157a1505c5e220c86500dabad7/Delivery/RFID-Fritz-v2.jpg)



## Software Steps:

* OS tested is bullseye for raspberry OS

1. First you are going to need **Enable SPI interface**. 

* Do this by typing **sudo raspi-config** in the terminal.

* Then selecting Interfacing Options. After which, enable the interface.

2. Reboot your pi.

* Once rebooted, update your pi by doing

* sudo apt-get update

* sudo apt-get upgrade

3. Install python3-dev and python3-pip

* sudo apt-get install python3-dev python3-pip

* sudo pip3 install spidev

4. Install mfrc522 libary by doing

* sudo pip3 install mfrc522

5. Error Checking

If you have any problems while installing the libraries. Please check with [this guide](https://pimylifeup.com/raspberry-pi-rfid-rc522/)


## Installing the program:

First download the code. Put it somewhere where you can run python3 via the terminal. (preferably /Home directory)

Simply, run the program in the terminal via. **Python3 /RFID-Project/Main_program/MainClient.py**

## Potential Errors:

If the program doesn't run. One might have to edit the MainClient.py code and insert a person.

Do this by running the MainClient.py with this code in the testCode() function:

**inputFirstName = people("INSERTFIRSTNAME", "INSERTLASTNAME", "None", RFID CODE OF YOUR CARD, numbersForASUID, "something@email.com", 111_111_111, "OnCampus"**

**inputDataBase.inputBasicInfoPeople(inputFirstName)**

You should get a Inputed messaged in the terminal if it worked

Note: the RFID Number is what gets checked for signing. Double check this





