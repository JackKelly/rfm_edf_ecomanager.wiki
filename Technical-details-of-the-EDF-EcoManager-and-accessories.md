Details.

#RF details

##Radio Frequency configuration summary
* 433.97 MHz (the Current Cost kit uses 433.90 MHz)
* 3.918 kbps datarate
* baseband bandwidth = 67 kHz

##Packet construction

Examples of packets transmitted over the air.  Note that the preamble and sync word are trimmed off by the RFM receiver.

* byte 0: 0x55 (preamble)
* bytes 1-2: 0x2D 0xD4 (sync word)
* bytes 3-14: 11 byte payload
* byte 15: checksum (modular sum) on 11 byte payload

###Payload 

Here's an example 11-byte payload:

```
00 01 02 03 04 05 06 07 08 09 10
52 55 10  0  3  0 41 4B  0  0 53
```

* The ID is somewhere within bytes 0-7
* Bytes 8 and 9 appear to be involved in communicating the measured watts value. Byte 9 is the most significant byte whilst byte 8 is the least significant byte.
* Byte 10 is always 0x53 when the EDF IAM turns on and 0x4F when it turns off.

##Pinging an EDF IAM

(just showing the 11-byte payload)

ping from EcoManager to plug A:
```46 55 10 00 01 00 50 53 00 00 4F```
 
and a reply from plug A
```52 55 10 00 01 00 41 4B 00 00 4F```

ping from EcoManager to plug B:
```46 55 10  0  3  0 50 53  0  0 4F```
 
and a reply from plug B
```52 55 10  0  3  0 41 4B  0  0 53```


#Links to EDF Shop

* [EDF EcoManager](https://shop.edfenergy.com/Item.aspx?id=539&CategoryID=1)
* [EDF Whole House Transmitter](https://shop.edfenergy.com/Item.aspx?id=547&CategoryID=1)
* [EDF Wireless Transmitter Plug](https://shop.edfenergy.com/Item.aspx?id=540&CategoryID=1)

#Compatibility between EDF EcoManager and Current Cost devices

See [this post by kevinT on homeautomationhub.com](http://www.homeautomationhub.com/content/edf-eco-manager#comment-2057) for a detailed explanation of what's compatible with what.