greatfet_i2c is a tool for talking to an I2C device with GreatFET

## Pin Usage

signal  | symbol | pin   
--------|--------|-------
SDA     |I2C0_SDA|J2.39
SCL     |I2C0_SCL|J2.40

## Example Usage

[scan(GreatFET)](https://github.com/greatscottgadgets/greatfet/blob/master/host/greatfet/commands/greatfet_i2c.py#L49) - scans the GreatFET I2C Bus for connected I2C devices

```
$ gf i2c -z
Working address(es):
0x40
0x41
```

[transmit(GreatFET, address, data, receive_length)](https://github.com/greatscottgadgets/greatfet/blob/master/host/greatfet/commands/greatfet_i2c.py#L57) - sends/receives data over the I2C bus to/from a device with the specified data, address, and number of bytes to receive

```
$ gf i2c 0x01 0x02 0x15 -a 0x40 -r 2 -v
Trying to find a GreatFET device...
GreatFET One found. (Serial number: 000057cc67e630318c57)
received bytes:
0x15
0x15
i2c status:
0x40

```
Transmits bytes '0x01', '0x02', and '0x15' to an I2C device with address 0x40 (Crocus in this case), receives 2 bytes in response, and displays the results.

## API 

* [I2CDevice(GreatFET, address)](https://github.com/greatscottgadgets/greatfet/blob/master/host/greatfet/peripherals/i2c_device.py#L8) - class representation of an I2C device that can send/receive data over the GreatFET I2C bus using the given address  
  * [transmit(data, receive_length)](https://github.com/greatscottgadgets/greatfet/blob/master/host/greatfet/peripherals/i2c_device.py#L40) - takes the I2C device address and passes that along to I2CBus.transmit(address, ...)
* [I2CBus(GreatFET)](https://github.com/greatscottgadgets/greatfet/blob/master/host/greatfet/peripherals/i2c_bus.py#L8) - class representation of a GreatFET I2C bus  
  * [attach_device(I2CDevice)](https://github.com/greatscottgadgets/greatfet/blob/master/host/greatfet/peripherals/i2c_bus.py#L46) - attaches a given I2C device to this bus.  
  * [transmit(address, data, receive_length)](https://github.com/greatscottgadgets/greatfet/blob/master/host/greatfet/peripherals/i2c_bus.py#L61) - sends data over the I2C bus to the address specified by the I2CDevice, and optionally recieves a 'receive_length' amount data in response.  
  * [scan()](https://github.com/greatscottgadgets/greatfet/blob/master/host/greatfet/peripherals/i2c_bus.py#L102) - returns the address(es) of working I2C devices connected to the GreatFET I2C bus.