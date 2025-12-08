# Welcome to the ioBroker.zigbee Wiki

<table><tr><td>
<img src="https://github.com/ioBroker/ioBroker.zigbee/raw/master/admin/zigbee.png">
</td><td>This wiki will provide information for operation and management of the ioBroker Zigbee Adapter. Most pages will be in english only. A dedicated documentation of basic functionalities is available in german (<a href="https://github.com/ioBroker/ioBroker.zigbee/blob/master/docs/de/readme.md">Deutsche Dokumentation</a>) and englisch (<a href="https://github.com/ioBroker/ioBroker.zigbee/blob/master/docs/en/readme.md">English Documentation</a>)
</td></tr></table>

# Table of content

## Adapter Installation

The adapter should **always** be installed using the iobroker admin interface. Installations directly from NPM or GitHub should only be done on direct request of the adapter developers.

## Adapter Configuration

After installation, the adapter is preconfigured with what the developers consider a good default set of parameters. This includes the encryption parameters for the zigbee network, which are randomized at first start. The user is required to provide the settings for
- the communication port (USB / TCP)
- the coordinator type (chipset / driver)
- the baud rate - **if** the driver uses this setting.

Additionally, it is advised to check the current channel load to pick the best zigbee channel for the new network.

Key items in the configuration are verified against an existing coordinator backup and the current recommended settings. This is done automatically upon loading the hardware tab. There are three possible results:
- a green check mark - this indicates that the value matches the existing coordinator backup
- a red X - this indicates that the value does **not** match the existing coordinator backup, or that no backup exists.
- a yellow triangle - this can appear beside either of the two previously described marks. It warns that a value is not within the recommended range for this configuration item.

With all settings set, the zigbee subsystem can be configured for automatic start at adapter start.

A step-by-step guide on how to best configure the adapter is available here.

### Basic configuration
### Advanced configuration
## Operation
### Device control
### Groups
### Map
### Bindings
### States
### Device query and payload based operation
## Model specific configuration
## Device specific configuration
## Data persistance
## Common errors and countermeasures

### Debugging device behaviour
