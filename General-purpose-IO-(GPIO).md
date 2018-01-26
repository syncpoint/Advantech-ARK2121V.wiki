# PCA9555 16-bit I2C-bus and SMBus I/O port with interrupt
The external GPIO pins on the ARK-2121V are connected to a [NXP PCA9555](https://www.nxp.com/docs/en/data-sheet/PCA9555.pdf) I/O chip.

## Detecting the PCA9555 base address

To probe the PCA9555 use the `i2cdetect` tool:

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

The device id of the GPIOchip is `0x27`.

## Instantiate a new device for PCA9555

`echo pca9555 0x27 > /sys/bus/i2c/devices/i2c-7/new_device`

Output from `dmesg`
```bash
[  720.441633] 7-0027 supply vcc not found, using dummy regulator
[  720.445516] pca953x 7-0027: interrupt support not compiled in
[  720.445615] i2c i2c-7: new_device: Instantiated device pca9555 at 0x27
```

Listing the content of `sys/class/gpio` shows a new gpio chip:

```bash
root@ark2121v:/# ls -all /sys/class/gpio/
total 0
drwxr-xr-x  2 root root    0 Jan 26 12:19 .
drwxr-xr-x 64 root root    0 Jan 26 12:09 ..
--w-------  1 root root 4096 Jan 26 12:09 export
lrwxrwxrwx  1 root root    0 Jan 26 12:19 gpiochip496 -> ../../devices/pci0000:00/0000:00:1f.3/i2c-7/7-0027/gpio/gpiochip496
--w-------  1 root root 4096 Jan 26 12:09 unexport
```

## Export GPIO pins to sysfs

Now the 16 GPIO pins can be made available to the sysfs. Please note that only 8 pins are accessible, 6 pins are wired as input pins, 2 are output pins. Repeat the following command for every pin you want to use:

```
echo 496 > /sys/class/gpio/gpiochip496
echo 497 > /sys/class/gpio/gpiochip496
echo 498 > /sys/class/gpio/gpiochip496
...
```

```bash
root@ark2121v:~# ls -all /sys/class/gpio/
total 0
drwxr-xr-x  2 root root    0 Jan 26 12:24 .
drwxr-xr-x 64 root root    0 Jan 26 12:09 ..
--w-------  1 root root 4096 Jan 26 12:24 export
lrwxrwxrwx  1 root root    0 Jan 26 12:22 gpio496 -> ../../devices/pci0000:00/0000:00:1f.3/i2c-7/7-0027/gpiochip0/gpio/gpio496
lrwxrwxrwx  1 root root    0 Jan 26 12:24 gpio497 -> ../../devices/pci0000:00/0000:00:1f.3/i2c-7/7-0027/gpiochip0/gpio/gpio497
lrwxrwxrwx  1 root root    0 Jan 26 12:24 gpio498 -> ../../devices/pci0000:00/0000:00:1f.3/i2c-7/7-0027/gpiochip0/gpio/gpio498
lrwxrwxrwx  1 root root    0 Jan 26 12:24 gpio499 -> ../../devices/pci0000:00/0000:00:1f.3/i2c-7/7-0027/gpiochip0/gpio/gpio499
lrwxrwxrwx  1 root root    0 Jan 26 12:24 gpio500 -> ../../devices/pci0000:00/0000:00:1f.3/i2c-7/7-0027/gpiochip0/gpio/gpio500
lrwxrwxrwx  1 root root    0 Jan 26 12:24 gpio501 -> ../../devices/pci0000:00/0000:00:1f.3/i2c-7/7-0027/gpiochip0/gpio/gpio501
lrwxrwxrwx  1 root root    0 Jan 26 12:24 gpio502 -> ../../devices/pci0000:00/0000:00:1f.3/i2c-7/7-0027/gpiochip0/gpio/gpio502
lrwxrwxrwx  1 root root    0 Jan 26 12:24 gpio503 -> ../../devices/pci0000:00/0000:00:1f.3/i2c-7/7-0027/gpiochip0/gpio/gpio503
--w-------  1 root root 4096 Jan 26 12:09 unexport
root@ark2121v:~#
```

Please note that the upper 8 GPIO pins (504 upwards) are not available via an external connector.

### GPIO pin mapping

Input:
* DI 0 => gpio503
* DI 1 => gpio502
* DI 2 => gpio501
* DI 3 => gpio500
* DI 4 => gpio499
* DI 5 => gpio498
 
Output:
* DO 0 => gpio497
* DO 1 => gpio496

When using the PCA9555 module all pins are initialized as input pins. On the ARK-2121V IO board the ports D0 and D1 are protected by a diode and can never be used as input pins. One has to apply the appropriate direction via `echo out > direction`.

## Interrupt support
To our knowledge interrupt support for the PCA955 is not available! Once again polling is required :-(

## Enable at boot time and make device accessible to users
Ubuntu executes scripts from `/etc/rc.local` as user root. In order to enable the PCA9555 and make it accessible to users we can use a simple shell script and run it at boot time:

```bash
#!/bin/sh
## /usr/local/bin/create-pca9555-device.sh ##

I2C_7_SYSFS=/sys/bus/i2c/devices/i2c-7
I2C_PCA9555_ADDRESS=0x27

if [ ! -d $I2C_7_SYSFS ]; then
    echo "i2c-7 device does not exist"
    exit 2
fi

echo pca9555 $I2C_PCA9555_ADDRESS > $I2C_7_SYSFS/new_device
chgrp -R i2c  $I2C_7_SYSFS/7-0027/

## export lower 8 GPIO pins and allow access for i2c group
for pin in `seq 496 503`;
do
    echo $pin > /sys/class/gpio/export
    chgrp -R i2c /sys/class/gpio/gpio$pin
done

## switch DO pins into "out" mode
for pin in `seq 502 503`;
do
    echo out > /sys/class/gpio/gpio$pin/direction
done
``` 

Make sure the script is owned by root `chown root:root /usr/local/bin/create-adxl345-device.sh` and make it executable `chmod ug+x /usr/local/bin/create-adxl345-device.sh`. 

Edit `/etc/rc.local` and add `/usr/local/bin/create-adxl345-device.sh`. After a reboot all users that are members of the `i2c` group may now access the accelerometer.