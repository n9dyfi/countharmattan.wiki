# Countharmattan
##  Introduction

This is a timer application for Meego/Harmattan by Jukka Nousiainen.
Cloned from the gitorious archive 08/2016.

The software is licensed under the Gnu Public License version 3.

This is a nice example how to use QML + some java code to implement a count down timer. Also a nice example how to use the Pathview QML element (used to set the start time) and a simple sound effect (an alarm sound when the count reaches zero). 

## Project setup

Prerequisites: Nokia QtSDK 1.2.1 and Qt Creator 2.4.1 (Qt 4.7.4).

Start QtCreator and create a new project:

* File>New File or Project>Project from Version Control>Git Repository Clone.
* Clone URL: https://github.com/n9dyfi/countharmattan.git 
* Branch: master (click the refresh button).

Target Setup: Qt Simulator

## Running

Click the run button to run the application in the Qt Simulator. Remember to choose com.nokia.extras platform = Harmattan in the simulator application settings.

Drag the numbers to set the start time. Then click on any number to start the count down. To get bigger numbers try the landscape mode.

![](https://cloud.githubusercontent.com/assets/6352990/17943452/1f1e694a-6a44-11e6-9883-b6df6e521a95.jpg)
