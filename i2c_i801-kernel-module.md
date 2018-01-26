# i2c_i801 kernel module
On Ubuntu 16.04.3 LTS the i2c_i801 kernel module is blacklisted. To remove it from the systemd blacklist one need to edit `/etc/modprobe.d/blacklist.conf`. Find the entry `blacklist i2c_i801` and either remove or comment it.

To load the module at system startup simply add `i2c_i801` into `/etc/modules`.