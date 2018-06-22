## The Basics

Qwiic RF is a packet radio system that's designed for sending short packets of sensor data from one Qwiic bus to another. Messages sent by one Qwiic RF are cached by the receiving Qwiic RF until they can be retrieved over the Qwiic bus. 

It may be useful to think of the Qwiic RF less in terms of a phone call and more in terms of a PO Box. Whenever you perform a .send() or .sendReliable() operation, you're sending a letter to another PO Box. The PO Box can only hold one letter, but you can check it as often as you like. The letter stays in your PO Box until you retrieve it using the .read() operation. 

Each Qwiic RF has three important Addresses: RF Address, Sync Word, and Paired Address. The RF Address is a unique one byte identifier which functions as the address of your "PO Box". Each radio can send a message directly to another radio's RF Address or to the Broadcast Address of 0xFF. The Sync Word is essentially a Network ID. Radios with different Sync Words cannot communicate with each other. The Paired Address is the RF Address of another radio which the Qwiic RF will use as the destination address of any packet for which a destination is not explicitly provided.

Each packet that is received using the Qwiic RF has the following construction:

\<start\>

* 1 byte Sequential Packet ID
* 1 byte Origin Address
* 1 byte Destination Address
* 1 byte SNR
* 1 byte RSSI
* 1 byte Reliable Send Indicator / Checksum
* 1 byte Reported Payload Length
* 32 byte (maximum) Payload (type String)

\<end\>

## .send() vs .sendReliable()

