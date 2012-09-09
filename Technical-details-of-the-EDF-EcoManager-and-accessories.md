   
#Introduction

[Current Cost](http://www.currentcost.com/) designed and manufacture a range of ["EcoManager"](http://www.edfenergy.com/products-services/for-your-home/ecomanager/) energy monitors for the utility company [EDF](http://www.edfenergy.com/).

##EDF Wireless Transmitter Plug (aka EDF IAM)
These are very similar to Current Cost IAMs except for several vital differences:

* Each EDF IAM can both send and receive (the CC IAMs can only send).
* Each EDF IAM also has a relay to turn the appliance on or off. This relay can be activated using the manual override switch on the EDF IAM or over RF.
* Each EDF IAM will only report its wattage when polled by the EDF EcoManager base station or when the manual override is pressed.
* The packets appear to include a simple checksum! (The CC Transmitters don't bother with a checksum.)

###Sample rate
It appears that it is possible to ping the EDF IAM as rapidly as you want but it appears that the EDF IAM only bothers to take a sample once every six seconds or so. In other words, it appears to not sample the wattage when you ping the EDF IAM but instead it asynchronously measures the wattage every six seconds or so and stores this value ready for transmission when you poll for it.

#RF details

##Radio Frequency configuration summary
* 433.97 MHz (the Current Cost kit uses 433.90 MHz)
* 3.918 kbps datarate
* baseband bandwidth = 67 kHz

##Packet construction

Examples of packets transmitted over the air.  Note that the preamble and sync word are trimmed off by the RFM receiver.  The data does not appear to be "manchesterised" (unlike the Current Cost packets).

* byte 0: 0x55 (preamble)
* bytes 1-2: 0x2D 0xD4 (sync word)
* bytes 3-14: 11 byte payload
* byte 15: checksum (modular sum) on 11 byte payload

###Payload 

Here's an example 11-byte payload:

(top row is just the byte number)
```
00 01 02 03 04 05 06 07 08 09 10
52 55 10  0  3  0 41 4B  0  0 53
```

* The ID is somewhere within bytes 0-7
* Bytes 8 and 9 appear to be involved in communicating the measured watts value. Byte 9 is the most significant byte whilst byte 8 is the least significant byte.
* Byte 10 is always 0x53 when the EDF IAM turns on and 0x4F when it turns off - IE bit 2 indicates the state of the IAM switch.

##Pinging an EDF IAM

The EDF IAM does not spontaneously transmit wattage data.  Instead it only transmits wattage data when polled by the EcoManager.  The delay between sending a ping and receiving a response is about 20ms.

(just showing the 11-byte payload)

ping from EcoManager to plug A
```
46 55 10 00 01 00 50 53 00 00 4F
```
 
and a reply from plug A
```
52 55 10 00 01 00 41 4B 00 00 4F
```

ping from EcoManager to plug B
```
46 55 10  0  3  0 50 53  0  0 4F
```
 
and a reply from plug B
```
52 55 10  0  3  0 41 4B  0  0 53
```


#Links to EDF Shop

* [EDF EcoManager](https://shop.edfenergy.com/Item.aspx?id=539&CategoryID=1)
* [EDF Whole House Transmitter](https://shop.edfenergy.com/Item.aspx?id=547&CategoryID=1)
* [EDF Wireless Transmitter Plug](https://shop.edfenergy.com/Item.aspx?id=540&CategoryID=1)

#Compatibility between EDF EcoManager and Current Cost devices

See [this post by kevinT on homeautomationhub.com](http://www.homeautomationhub.com/content/edf-eco-manager#comment-2057) for a detailed explanation of what's compatible with what.

#External links

* ["Eco Manager Teardown and help identify RF" forum thread on JeeLabs](http://forum.jeelabs.net/node/661)
* [Jack Kelly's notes on pinging an EDF IAM](http://jack-kelly.com/success_pinging_edf_iam_and_receiving_response)