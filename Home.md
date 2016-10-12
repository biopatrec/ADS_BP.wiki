Welcome to the ADS_BP wiki!

##ADS BP 
ADS_BP provides a **low-cost** open-source solution for signal conditioning of bioelectric signals. This can be used conjointly with a micro-controller unit and a software as a human-machine interfacing system . This PCB provides the Analog Front End(AFE) and the communication for a 2 part signal acquisition system.

This project was motivated by the need for hardware for the acquisition of the bioelectric signals to be used with [BioPatRec](https://github.com/biopatrec/biopatrec/wiki) 

##ARCHITECTURE OVERVIEW
###Features
* [ADS1299](http://www.ti.com/product/ADS1299) providing 8 simultaneous bipolar channels at 24 bit resolution. 
* Allows multiple stacking of other ADS_BP boards allowing higher channel acquisition with the ability to set Master/Slave status with jumpers
* opto-isolated USB port .
* Allows RC filtering of input signals (optional)
* Leads' shielding amplifier (optional)
* Programmable Gain: 1, 2, 4, 6, 8, 12, 24

