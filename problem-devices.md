
Be careful with the following devices if there are several of them in the zigbee network

Vorsicht bei folgenden Geräten wenn mehrere davon im Zigbee Netz sind



***

* [Immax 07048L](https://www.zigbee2mqtt.io/devices/07048L.html) - Will cause Xiaomi Aqara switches to loose connection to the zigbee Network if they are routed past this plug. Similar behavior may exist for other battery powered Aqara devices, but this has not yet been confirmed
* [Tuya TS01212 / Blitzwolf BW-SHP13](https://www.zigbee2mqtt.io/devices/TS0121_plug.html) - May only operate on ZLL channels (11,15,20,25 - see [Issue #909](https://github.com/ioBroker/ioBroker.zigbee/issues/909)).
May cause network issues if present in large numbers due to the need of being polled every n seconds.
* [Osram/Ledvance Plug](https://www.zigbee2mqtt.io/devices/AB3257001NJ.html) - Does not report LQI and Routing information. Presence may cause issues with the display of the network map. 
* 4- NOKS devices are known to refuse pairing and interview. Support foo these devices is highly unlikely. 
