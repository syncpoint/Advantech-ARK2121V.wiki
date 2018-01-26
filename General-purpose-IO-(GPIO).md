The external GPIO pins on the ARK-2121V are connected to a [NXP PCA9533](https://www.nxp.com/docs/en/data-sheet/PCA9555.pdf) I/O chip.

## Instantiate a new device for PCA9533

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

```echo 496 > /sys/class/gpio/gpiochip496```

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
lrwxrwxrwx  1 root root    0 Jan 26 12:24 gpio504 -> ../../devices/pci0000:00/0000:00:1f.3/i2c-7/7-0027/gpiochip0/gpio/gpio504
lrwxrwxrwx  1 root root    0 Jan 26 12:24 gpio505 -> ../../devices/pci0000:00/0000:00:1f.3/i2c-7/7-0027/gpiochip0/gpio/gpio505
lrwxrwxrwx  1 root root    0 Jan 26 12:24 gpio506 -> ../../devices/pci0000:00/0000:00:1f.3/i2c-7/7-0027/gpiochip0/gpio/gpio506
lrwxrwxrwx  1 root root    0 Jan 26 12:24 gpio507 -> ../../devices/pci0000:00/0000:00:1f.3/i2c-7/7-0027/gpiochip0/gpio/gpio507
lrwxrwxrwx  1 root root    0 Jan 26 12:24 gpio508 -> ../../devices/pci0000:00/0000:00:1f.3/i2c-7/7-0027/gpiochip0/gpio/gpio508
lrwxrwxrwx  1 root root    0 Jan 26 12:24 gpio509 -> ../../devices/pci0000:00/0000:00:1f.3/i2c-7/7-0027/gpiochip0/gpio/gpio509
lrwxrwxrwx  1 root root    0 Jan 26 12:24 gpio510 -> ../../devices/pci0000:00/0000:00:1f.3/i2c-7/7-0027/gpiochip0/gpio/gpio510
lrwxrwxrwx  1 root root    0 Jan 26 12:24 gpio511 -> ../../devices/pci0000:00/0000:00:1f.3/i2c-7/7-0027/gpiochip0/gpio/gpio511
lrwxrwxrwx  1 root root    0 Jan 26 12:20 gpiochip496 -> ../../devices/pci0000:00/0000:00:1f.3/i2c-7/7-0027/gpio/gpiochip496
--w-------  1 root root 4096 Jan 26 12:09 unexport
root@ark2121v:~#
```

### GPIO pin mapping

* DI 0 => gpio503
* DI 1 => gpio502
* DI 2 => gpio501
* DI 3 => gpio500
* DI 4 => gpio499
* DI 5 => gpio498
* DO 0 => gpio497
* DO 1 => gpio496