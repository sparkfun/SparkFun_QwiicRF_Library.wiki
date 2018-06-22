This is a quick library reference that you can use to identify useful functions.

**Radio Status Functions**
* [.getStatus()](https://github.com/sparkfun/SparkFun_QwiicRF_Library/wiki/.getStatus())
* [.isReady()](https://github.com/sparkfun/SparkFun_QwiicRF_Library/wiki/.isReady())
* [.hasPayload()](https://github.com/sparkfun/SparkFun_QwiicRF_Library/wiki/.hasPayload())
* [.waitingForAck()](https://github.com/sparkfun/SparkFun_QwiicRF_Library/wiki/.waitingForAck())
* [.reliableFailed()](https://github.com/sparkfun/SparkFun_QwiicRF_Library/wiki/.reliableFailed())

**Send and Receive Functions**
* [.send()](https://github.com/sparkfun/SparkFun_QwiicRF_Library/wiki/.send(byte-address,-String-payload))
* [.sendReliable()](https://github.com/sparkfun/SparkFun_QwiicRF_Library/wiki/.sendReliable(byte-address,-String-payload))
* [.setReliableSendTimeout()](https://github.com/sparkfun/SparkFun_QwiicRF_Library/wiki/.setReliableSendTimeout(byte-seconds))
* [.read()](https://github.com/sparkfun/SparkFun_QwiicRF_Library/wiki/.read())
* [.getPayloadSize()](https://github.com/sparkfun/SparkFun_QwiicRF_Library/wiki/.getPayloadSize())

**Radio Settings Functions**
* [.getSyncWord()](https://github.com/sparkfun/SparkFun_QwiicRF_Library/wiki/.getSyncWord())
* [.setSyncWord()](https://github.com/sparkfun/SparkFun_QwiicRF_Library/wiki/.setSyncWord(byte-syncword))
* [.getRFAddress()](https://github.com/sparkfun/SparkFun_QwiicRF_Library/wiki/.getRFAddress())
* [.setRFAddress()](https://github.com/sparkfun/SparkFun_QwiicRF_Library/wiki/.setRFAddress(byte-address))
* [.getPairedAddress()](https://github.com/sparkfun/SparkFun_QwiicRF_Library/wiki/.getPairedAddress())
* [.setPairedAddress()](https://github.com/sparkfun/SparkFun_QwiicRF_Library/wiki/.setPairedAddress(byte-address))
* [.setSpreadFactor()](https://github.com/sparkfun/SparkFun_QwiicRF_Library/wiki/.setSpreadFactor(byte-spreadfactor))
* [.setTXPower()](https://github.com/sparkfun/SparkFun_QwiicRF_Library/wiki/.setTXPower(byte-power))
* [.setI2CAddress()](https://github.com/sparkfun/SparkFun_QwiicRF_Library/wiki/.setI2CAddress(byte-address))

**Packet Metadata Functions**
* [.getPacketRSSI()](https://github.com/sparkfun/SparkFun_QwiicRF_Library/wiki/.getPacketRSSI())
* [.getPacketSNR()](https://github.com/sparkfun/SparkFun_QwiicRF_Library/wiki/.getPacketSNR())
* [.getPacketOrigin()](https://github.com/sparkfun/SparkFun_QwiicRF_Library/wiki/.getPacketOrigin())
* [.getPacketDestination()](https://github.com/sparkfun/SparkFun_QwiicRF_Library/wiki/.getPacketDestination())
* [.getPacketID()](https://github.com/sparkfun/SparkFun_QwiicRF_Library/wiki/.getPacketID())