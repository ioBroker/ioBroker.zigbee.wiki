```
zigbee.0	2020-06-07 21:36:07.890	error	at Znp.<anonymous> (/opt/iobroker/node_modules/zigbee-herdsman/dist/adapter/z-stack/znp/znp.js:113:32)
zigbee.0	2020-06-07 21:36:07.890	error	(8304) Error: Error while opening serialport 'Error: Error Resource temporarily unavailable Cannot lock port'
zigbee.0	2020-06-07 21:36:07.888	error	(8304) Failed to start Zigbee

```

wichtig ist **Error: Error while opening serialport**

* Adapter stop
* Stick raus
* Stick wieder rein 
* Adapter start

----------------------------------------------------
```
zigbee.0	2020-06-20 22:01:15.881	error	at rejected (/opt/iobroker/node_modules/zigbee-herdsman/dist/controller/model/endpoint.js:6:65)
zigbee.0	2020-06-20 22:01:15.881	error	at Generator.throw (<anonymous>)
zigbee.0	2020-06-20 22:01:15.881	error	at Endpoint.<anonymous> (/opt/iobroker/node_modules/zigbee-herdsman/dist/controller/model/endpoint.js:365:23)
zigbee.0	2020-06-20 22:01:15.881	error	(3941) Error on send command to 0x7cb03eaa00a99422. Error: Error: Command 0x7cb03eaa00a99422/3 genOnOff.on({},{"timeout":10000,"disableResponse":false,"disableDefaultResponse":false,"direction":0,"s`
```

Keine Verbindung zum Gerät oder Gerät antwortet nicht

----------------------------------------------------