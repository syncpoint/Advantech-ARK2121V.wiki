## ADXL345 Accelerometer
Advantech uses an ADXL345 3-axis accelerometer from Analog Devices. It is connected to the i801 i2c bus. To make use of the accelerometer several steps are required.

### i2c_i801 kernel module
On Ubuntu 16.04.3 LTS the kernel modules is blacklisted. To remove it from the systemd blacklist one need to edit `/etc/modprobe.d/blacklist.conf`. Find the entry `blacklist i2c_i801` and either remove or comment it.

To load the module at system startup simply add `i2c_i801` to `/etc/modules`.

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

The device id if the accelerometer is `0x1d`.

