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