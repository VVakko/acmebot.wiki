# Raspberry Pi Software

## OS Installation

- The **Ubuntu** website has [detailed instructions](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi) which describes the process of installing any operating system (**Raspberry Pi OS**, **Ubuntu Desktop**, **Ubuntu Server**, etc.) on **Raspberry Pi** using the utility [**Raspberry Pi Imager**](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#2-prepare-the-sd-card).
- Let's launch [**Raspberry Pi Imager**](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#2-prepare-the-sd-card) and write the image of **Ubuntu Server 22.04 LTS** to a **microSD** card for **Raspberry Pi 4**.
- Select the operating system to install `Choose OS` -> `Other general-purpose OS` -> `Ubuntu` -> `Ubuntu Server 22.04.x LTS (64-bit)`.
- Next, choose the storage device for writing the operating system image (**microSD** card).
- Now click on the gear image in the lower right corner [**Raspberry Pi Imager**](https://ubuntu.com/tutorials/how-to-install-ubuntu-on-your-raspberry-pi#2-prepare-the-sd-card) , to further configure the operating system.
  - Specify the host name of **Raspberry Pi**, `acmebot01` for example;
  - Enable **SSH** for remote access (you can set public-key authentication only);
  - Enter the username and password under which we will connect to **Raspberry Pi**;
  - Configure **Wi-Fi** (for automatic connection at startup);
  - Specify the time zone and keyboard layout (choose the `us` item, we will add the second keyboard layout later);
  - And finally, turn off the telemetry and check the box next to **Eject media when finished**;
  - After that, click on the button **Save** in the settings windows and then on the **Write** button on the main screen;
  - A warning will appear that all existing data on the **microSD** card will be erased, press the **Yes** button to start writing.
- It will take about 5 minutes to write the operating system to a **microSD** card and check the written data. After the program is finished, a message will appear that the **microSD** card can be removed. Click on the button **Continue**, take the card and try to start our **Raspberry Pi** from it.
- After starting **Ubuntu Server**, a **Wi-Fi** connection will be established in a few seconds and the system will start updating automatically. After the update is completed, you can connect to **Raspberry Pi** via **SSH**.
<p align="center">
  <img width="680" alt="software-01-raspberry-pi-imager" src="https://github.com/VVakko/acmebot/assets/26070386/3a93654a-1bdb-40d6-bee0-4169ad3faa7b">
</p>


## OS Setup

### Setting up the Russian language in the console

```sh
# Generating Russian UTF-8 locale
$ sudo sed -i '/ru_RU.UTF-8/s/^# //g' /etc/locale.gen
$ sudo locale-gen
$ sudo localectl set-locale LANG="ru_RU.UTF-8" LC_NUMERIC="C" LC_TIME="POSIX" LC_MESSAGES="POSIX"

# Enabling the ability to enter Russian characters in the console
$ sudo dpkg-reconfigure keyboard-configuration
    Keyboard model: **Generic 105-key PC**
    Country of origin for the keyboard: **Russian**
    Keyboard layout: **Russian**
    Method for toggling layouts: **Control+Shift**
    Method for temporary toggling: **No temporary switch**
    Key to function as AltGr: **The default for the keyboard layout**
    Compose key: **Right Alt (AltGr)**
$ sudo setupcon

# Checking the locale settings
$ localectl status
   System Locale: LANG=ru_RU.UTF-8
                  LC_NUMERIC=C
                  LC_TIME=POSIX
                  LC_MESSAGES=POSIX
       VC Keymap: n/a
      X11 Layout: us,ru
       X11 Model: pc105
     X11 Variant: ,
     X11 Options: grp:ctrl_shift_toggle,compose:ralt,grp_led:scroll

# Now you can check the layout switching by **Ctrl+Shift** and entering Russian characters in the console
```


### Updating **Ubuntu** system

```sh
# Updating the **Ubuntu Server**
$ sudo apt update
$ sudo apt upgrade -y

# Disabling system services that may interfere with us
$ sudo systemctl disable apt-daily.timer
$ sudo systemctl disable apt-daily-upgrade.timer
$ sudo systemctl disable ua-timer.timer
$ sudo systemctl disable ubuntu-advantage.service
$ sudo systemctl disable unattended-upgrades.service
```


### Disable serial console on `/dev/serial0` (`ttyS0`)

```sh
$ sudo sed -i 's/console=serial0,[0-9]\+ //' /boot/firmware/cmdline.txt
```


### Updating **RPi** bootloader

```
$ sudo rpi-eeprom-update -a
*** INSTALLING EEPROM UPDATES ***

BOOTLOADER: update available
   CURRENT: Thu Sep  3 12:11:43 UTC 2020 (1599135103)
    LATEST: Tue Jan 25 14:30:41 UTC 2022 (1643121041)
   RELEASE: default (/lib/firmware/raspberrypi/bootloader/default)
            Use raspi-config to change the release.

  VL805_FW: Dedicated VL805 EEPROM
     VL805: up to date
   CURRENT: 000138a1
    LATEST: 000138a1
   CURRENT: Thu Sep  3 12:11:43 UTC 2020 (1599135103)
    UPDATE: Tue Jan 25 14:30:41 UTC 2022 (1643121041)
    BOOTFS: /boot/firmware

EEPROM updates pending. Please reboot to apply the update.
To cancel a pending update run "sudo rpi-eeprom-update -r".

# Turn off the rainbow splash screen and turn on the RTC module
$ sudoedit /boot/firmware/config.txt
[pi4]
# Disable rainbow splash screen
disable_splash=1
# Turning on RTC DS3231
dtoverlay=i2c-rtc,ds3231

# Rebooting **Raspberry Pi**
$ sudo reboot

# Checking the **Raspberry Pi** bootloader version
$ sudo rpi-eeprom-update
BOOTLOADER: up to date
   CURRENT: Tue Jan 25 14:30:41 UTC 2022 (1643121041)
    LATEST: Tue Jan 25 14:30:41 UTC 2022 (1643121041)
   RELEASE: default (/lib/firmware/raspberrypi/bootloader/default)
            Use raspi-config to change the release.

  VL805_FW: Dedicated VL805 EEPROM
     VL805: up to date
   CURRENT: 000138a1
    LATEST: 000138a1
```


### Removing the `snap` subsystem

```sh
$ snap list
Name    Version        Rev    Tracking       Publisher    Notes
core20  20230613       1953   latest/stable  canonical**  base
lxd     5.0.2-838e1b2  24326  5.0/stable/…   canonical**  -
snapd   2.59.5         19459  latest/stable  canonical**  snapd
$ sudo systemctl disable snapd.service
$ sudo systemctl disable snapd.socket
$ sudo systemctl disable snapd.seeded.service
$ sudo snap remove lxd
$ sudo snap remove core20
$ sudo snap remove snapd
$ sudo apt autoremove --purge snapd -y
$ sudo rm -rf /var/cache/snapd/
```


### Disabling DNSSec in `systemd-resolved`

```sh
# Disabling DNSSec for preventing warnings in syslog:
# systemd-resolved: Using degraded feature set UDP instead of UDP+EDNS0 for DNS server ...
$ sudo sed -i '/DNSSEC=no/s/^#//g' /etc/systemd/resolved.conf
$ sudo systemctl restart systemd-resolved.service
```


### Enabling hardware `watchdog`

```sh
$ sudo cat /lib/modules/$(uname -r)/modules.builtin | grep wdt
kernel/drivers/watchdog/bcm2835_wdt.ko
$ sudo cat /var/log/kern.log* | grep watchdog | tail -n 3
Feb 17 17:36:53 acmebot kernel: [    0.982121] bcm2835-wdt bcm2835-wdt: Broadcom BCM2835 watchdog timer
$ sudo apt install watchdog -y
$ sudoedit /etc/watchdog.conf
watchdog-device         = /dev/watchdog
watchdog-timeout        = 15
realtime                = yes
priority                = 1
max-load-1              = 24
$ sudo systemctl enable watchdog.service
$ sudo systemctl restart watchdog.service
$ sudo systemctl status watchdog.service 
● watchdog.service - watchdog daemon
     Loaded: loaded (/lib/systemd/system/watchdog.service; enabled; vendor preset: enabled)
     Active: active (running) since Sun 2023-06-25 22:52:14 MSK; 20s ago
    Process: 3687 ExecStartPre=/bin/sh -c [ -z "${watchdog_module}" ] || [ "${watchdog_module}" = "none" ] || /sbin/modprobe $watchdog_module (code=exited, status=0/SUCCESS)
    Process: 3688 ExecStart=/bin/sh -c [ $run_watchdog != 1 ] || exec /usr/sbin/watchdog $watchdog_options (code=exited, status=0/SUCCESS)
   Main PID: 3690 (watchdog)
      Tasks: 1 (limit: 4416)
     Memory: 484.0K
        CPU: 22ms
     CGroup: /system.slice/watchdog.service
             └─3690 /usr/sbin/watchdog

Jun 25 22:52:14 acmebot watchdog[3690]:  interface: no interface to check
Jun 25 22:52:14 acmebot watchdog[3690]:  temperature: no sensors to check
Jun 25 22:52:14 acmebot watchdog[3690]:  no test binary files
Jun 25 22:52:14 acmebot watchdog[3690]:  no repair binary files
Jun 25 22:52:14 acmebot watchdog[3690]:  error retry time-out = 60 seconds
Jun 25 22:52:14 acmebot watchdog[3690]:  repair attempts = 1
Jun 25 22:52:14 acmebot watchdog[3690]:  alive=/dev/watchdog heartbeat=[none] to=root no_act=no force=no
Jun 25 22:52:14 acmebot watchdog[3690]: watchdog now set to 15 seconds
Jun 25 22:52:14 acmebot watchdog[3690]: hardware watchdog identity: Broadcom BCM2835 Watchdog timer
Jun 25 22:52:14 acmebot systemd[1]: Started watchdog daemon.
```


### Setting up a working environment

```sh
$ sudo apt install build-essential mc pinfo
```

For comfortable work in the console, not so much is required – the usual aliases, environment variables, locale settings, readline settings (files `~/.inputrc`, `~/.screenrc`), etc. And it is desirable that all these settings are the same, no matter in which console you are working right now, in **Ubuntu**, **macOS** or **Raspberry Pi**. Detailed instructions on setting up `bash` can be found at this [link](https://limesdr.ru/en/2019/02/10/bash-settings/) on my website.
