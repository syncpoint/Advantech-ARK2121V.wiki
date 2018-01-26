The external GPIO pins on the ARK-2121V are connected to a [NXP PCA9533](https://www.nxp.com/docs/en/data-sheet/PCA9555.pdf) I/O chip.

## Instantiate a new device for PCA9533

`echo gpio-pca953x 0x27 > /sys/bus/i2c/devices/i2c-7/new_device`

Output from `dmesg`
```bash
[ 4953.113225] i2c i2c-7: client [gpio-pca953x] registered with bus id 7-0027
[ 4953.113233] i2c i2c-7: new_device: Instantiated device gpio-pca953x at 0x27
```