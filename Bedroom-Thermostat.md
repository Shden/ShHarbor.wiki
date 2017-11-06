* Board version: 0.2.1
* Firmware version: 800 series
* MAC address: 18:fe:34:dc:89:12
* IP address: 192.168.1.81

![flashing board version 0.2.1](https://github.com/Shden/ShHarbor/blob/master/thermostat/doc/flashing-new.jpg)

## Configuration
    curl -X PUT http://192.168.1.81/Active?active=1
    curl -X PUT http://192.168.1.81/TargetTemperature?temp=22.5