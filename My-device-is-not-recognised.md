# How to deal with devices which are not recognised (correctly)


You have a device which is not recognised correctly by the Adapter. At this point, you need to find answers to a few questions.

## Information gathering

First and foremost: Is this device supported by the zigbee-herdsman-converters library. If it is not supported, it will not be available to control in this adapter either. The library is linked to the zigbee2mqtt project which holds an up to date [list of devices](https://www.zigbee2mqtt.io/information/supported_devices.html) which are supported together with their characteristic on their web page.

Any device which is not explicitly listed on this page will most likely not be supported. There are some cases of whitelabeled devices which will be supported despite not being listed separately, but this is a hit or miss scenario.

The second question is not as simple to answer - when was the support introduced, and which version of the library is needed to support this device. This information is of interest as the adapter will always be a few version numbers below the latest zigbee-herdsman-converters version, due to the risk changes in the library breaking adapter functionality. Unfortunately, there is no easy way to determine this.

Next on the list is the Adapter version you are currently running. As long as you are running the current **stable** release version, a delay of 4 to 8 weeks between release of support for a new device in the zigbee-herdsman-converters library and the zigbee adapter is to be expected. If you are running the current **latest** version, this delay will be shortened to 1 to 4 weeks. The shortest delay (sometimes less than a week) can be achieved by running the current developer version from GitHub. This option includes the risk of bugs / odd behaviour as this version is under development, and while the developers work hard to not introduce any bugs some still find their way into the code at some time. In addition to that, you will also be treated to new experimental features which may or may not find their way into the latest version.

## Actions

Once you have determined the current situation, 4 options remain:
1. the device is supported in a newer version of the iobroker.zigbee adapter. In this case, you can install said version and use the device
2. the device is supported by the zigbee-herdsman-converters library but not by any installable iobroker.zigbee adapter. This leaves you with a choice of either patching the version you have / want to install or waiting for the developers to make the step to the newer herdsman library.
3. the device is not supported. Again you have 2 options: Either find someone to implement the device for you or attempt to implement the device support yourself. For the latter case, please refer to [this](https://github.com/ioBroker/ioBroker.zigbee/wiki/How-to-support-a-new-device) document.
4. the device is supported in general but it is lacking features or there are bugs with the support. There is no cookie cutter response for this case, so i would advice to open an issue on the adapter to get this situation resolved.