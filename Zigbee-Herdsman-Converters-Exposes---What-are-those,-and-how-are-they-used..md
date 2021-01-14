**WIP - this page is under construction - the information is incomplete.**

With the recent updates in the zigbee-herdsman-converters project, the converters have learned a new trick - exposes.

## What are exposes and why are they good for us
through exposes the converters can tell a client (i.e. the iobroker.zigbee adapter) which functionalities a device can offer. This definition includes additional data which enables the client to set up its own actions automatically based on the provided information. This means that a device which is _exposing_ all its functions can be supported by the zigbee adapter with no code change in the adapter itself.

## How are they defined
The definitions for each device in the zigbee-herdsman-converters are placed in the file devices.js. 

```
    {
        zigbeeModel: ['TS130F'],
        model: 'TS130F',
        vendor: 'TuYa',
        description: 'Curtain/blind switch',
        fromZigbee: [fz.cover_position_tilt, fz.tuya_backlight_mode, fz.tuya_cover_options],
        toZigbee: [tz.cover_state, tz.cover_position_tilt, tz.tuya_cover_calibration, tz.tuya_cover_reversal, tz.tuya_backlight_mode],
        exposes: [e.cover_position(), exposes.enum('moving', exposes.access.STATE, ['UP', 'STOP', 'DOWN']),
            exposes.binary('calibration', exposes.access.ALL, 'ON', 'OFF'),
            exposes.enum('backlight_mode', exposes.access.ALL, ['LOW', 'MEDIUM', 'HIGH']),
            exposes.binary('motor_reversal', exposes.access.ALL, 'ON', 'OFF')],
    },
```

The code above describes a specific Curtain/blind switch. The hardware is identified by the model ID sent through the zigbee network. This must match one of the strings listed as _zigbeeModel_. For some devices - most notably TuYa and TuYa compatible devices, the model ID sent by the device is not unique, so instead of the _zigbeeModel_ entry, a _fingerprint_ entry can be used to identify the device. 
`        fingerprint: [{modelID: 'TS0601', manufacturerName: '_TZE200_nkjintbl'}],` In this case, all items in the fingerprint must match the description in order for the device being matched to the configuration.

_model_, _vendor_ and _description_ are made available to the client for information.

_fromZigbee_ and _toZigbee contain references to the converters used to convert zigbee datagrams into standard Key/Value pairs for or vice versa for further processing. Without these converters, the zigbee adapter cannot communicate with the device outside the developer tab.

_exposes_ is what this page is about.

**Note**: Some devices, especially lights and lamps will lack _fromZigbee_, _toZigbee_ and _exposes_ definitions. Instead, they feature a single _extends_ entry. In this case, the extended entry already provides fitting converters and exposes for the device. When implementing a light device in the zigbee-herdsman-converters, extending a well defined preset is preferred over copying entries.

The exposes reference to a number of functions defined in the file lib/exposes.

## How are they used

## What do i do if a device exposes a feature but no states are generated for this feature.