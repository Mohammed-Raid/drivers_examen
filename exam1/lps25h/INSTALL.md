# LPS25H driver installation (Raspberry Pi 3, kernel 6.12.61-v7)

Sensor: LPS25H on I2C1 (GPIO2/GPIO3), address 0x5C, WHO_AM_I = 0xBD.
Interface: /dev/lps25h, one measurement per open/read, value in millidegrees Celsius.
User application: lps25h_app [count] (future fan controller goes here, not in the driver).

On the board:

    mkdir -p /lib/modules/$(uname -r)/extra
    cp lps25h.ko /lib/modules/$(uname -r)/extra/
    depmod -a
    mount /dev/mmcblk0p1 /mnt/boot
    cp lps25h.dtbo /mnt/boot/overlays/
    echo "dtoverlay=lps25h" >> /mnt/boot/config.txt
    mkdir -p /lib/firmware && cp lps25h.dtbo /lib/firmware/
    cp lps25h_app /usr/bin/
    cp S90lps25h /etc/init.d/ && chmod +x /etc/init.d/S90lps25h
    sync && reboot

After reboot: lsmod | grep lps25h ; lps25h_app 3
