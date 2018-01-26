## ADXL345 Accelerometer
Advantech uses an ADXL345 3-axis accelerometer from Analog Devices. It is connected to the i801 i2c bus. To make use of the accelerometer several steps are required.

### i2c_i801 kernel module
On Ubuntu 16.04.3 LTS the i2c_i801 kernel module is blacklisted. To remove it from the systemd blacklist one need to edit `/etc/modprobe.d/blacklist.conf`. Find the entry `blacklist i2c_i801` and either remove or comment it.

To load the module at system startup simply add `i2c_i801` into `/etc/modules`.

### Detecting the accelerometer
After loading the `i2c_i801` module (either at during system startup or applying `modprobe i2c_i801`) a new i2c bus with id 7 shows up in `/sys/bus/i2c/devices`. To probe the ADXL345 use the `i2cdetect` tool:

```bash
root@ark2121v:/# i2cdetect -y 7
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- 08 -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- 18 -- -- -- -- 1d -- --
20: -- -- -- -- -- -- -- 27 -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: 50 -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
```

The device id of the accelerometer is `0x1d`.

### Enabling the accelerometer
In order to allow access to the accelerometer from userspace one need to create a new device:

```bash
root@ark2121v:/# echo adxl34x 0x1d > /sys/bus/i2c/devices/i2c-7/new_device
```
After completing successfully a new device has been created: `/sys/bus/i2c/devices/i2c-7/7-001d/`

### Enable at boot time and make device accessible to users
Ubuntu executes scripts from `/etc/rc.local` as user root. In order to enable the ADXL345 accelerometer and make it accessible to users we can use a simple shell script and run it at boot time:

```bash
#!/bin/sh
## /usr/local/bin/create-adxl345-device.sh ##

I2C_7_SYSFS=/sys/bus/i2c/devices/i2c-7
I2C_ADXL345_ADDRESS=0x1d

if [ ! -d $I2C_7_SYSFS ]; then
        echo "i2c-7 device does not exist"
        exit 2
fi

echo adxl34x $I2C_ADXL345_ADDRESS > $I2C_7_SYSFS/new_device
chgrp -R i2c  $I2C_7_SYSFS/7-001d/
``` 

Make sure the script is owned by root `chown root:root /usr/local/bin/create-adxl345-device.sh` and make it executable `chmod ug+x /usr/local/bin/create-adxl345-device.sh`. 

Edit `/etc/rc.local` and add `/usr/local/bin/create-adxl345-device.sh`. After a reboot all users that are members of the `i2c` group may now access the accelerometer.

### ADXL345 wiring
Sadly it seems that Advantech decided not to connect any of the ADXL345 interrupt outputs to a GPIO input of the processor. To our knowledge there is no way to use the interrupt lines and execute a handler.

### Using nodejs to interact with the accelerometer
We are building a crash sensor with nodejs. Since the interrupt lines for the accelerometer are not wired to any GPIO we need to do cyclic polling. On one hand polling is quite expensive with regard to CPU utilization so we are forced to choose a corresponding duration for the polling interval. On the other hand we don't want to miss a single value from the accelerometer. Employing the FIFO buffer of the accelerometer we are able to use polling (approximately every 400ms ) and still do not miss any g-force value.

Please see our [modified nodejs ADXL345-sensor library](https://github.com/syncpoint/adxl345-sensor). Thanks to [SkylarStein](https://github.com/skylarstein) who did a fantastic job!

### ADXL345 Data Sheet and Application Manuals

[ADXL345 Data Sheet](http://www.analog.com/media/en/technical-documentation/data-sheets/ADXL345.pdf)

[ADXL345 FIFO Application Note: Utilization of the First In, First Out (FIFO) Buffer](http://www.analog.com/media/en/technical-documentation/application-notes/AN-1025.pdf)