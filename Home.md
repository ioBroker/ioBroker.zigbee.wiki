# Welcome to the ioBroker.zigbee 

![](https://github.com/ioBroker/ioBroker.zigbee/raw/master/admin/zigbee.png)

### Network size (Koenkk)
The CC2531 USB sniffer [zigbee2mqtt firmware](https://github.com/ioBroker/ioBroker.zigbee/wiki/Firmware) has a limit of 15 **direct** children. This means 1 coordinator + 15 end devices and 0 routers.

However by adding routers to your network you can overcome the limit of 15 devices. This means that, e.g. a network of 1 coordinator, 1 router and 50 end devices is possible.

Routers are **all** power Devices. 
For example:
* Bulbs
* Plugs

***

Der CC2531 Sniffer hat eine Limitierung auf direkt verbundene Geräte. Es ist möglich 15 Geräte direkt mit dem Stick zu vebinden (egal ob stromgebunden oder Batterie betrieben). 
Diese Limittierung fällt weg wenn sich ein Router (an Strom gebundenes Gerät) im Netzwerk befindet.
Das bedeutet, dass 1 Koordinator (CC2531) und 1 Router = 50 Endgeräten möglich sind.

Als Router fungieren **alle** am Strom hängenden Geräte. 
Dazu zählen : 
* Lampen
* Steckdosen



[ZigBee-Network](https://koenkk.github.io/zigbee2mqtt/information/zigbee_network.html)
