# Welcome to the ioBroker.zigbee 

![](https://github.com/ioBroker/ioBroker.zigbee/raw/master/admin/zigbee.png)

### Network size (Koenkk)
The CC2531 USB sniffer [zigbee2mqtt firmware](https://github.com/Koenkk/zigbee2mqtt/wiki/Getting-started#2-flashing-the-cc2531-usb-stick) has a limit of 35 **direct** children. This means 1 coordinator + 35 end devices and 0 routers.

However by adding routers to your network you can overcome the limit of 35 devices. This means that, e.g. a network of 1 coordinator, 1 router and 50 end devices is possible.


***

Der CC2531 Sniffer hat eine Limitierung auf direkt verbundene Geräte. Es ist möglich 35 Geräte direkt mit dem Stick zu vebinden (egal ob stromgebunden oder Batterie betrieben). 
Diese Limittierung fällt weg wenn sich ein Router (an Strom gebundenes Gerät) im Netzwerk befindet.
Das bedeutet, dass 1 Koordinator (CC2531), 1 Router und 50 Endgeräten möglich sind.

* [ZigBee-Network](https://github.com/Koenkk/zigbee2mqtt/wiki/ZigBee-network)
