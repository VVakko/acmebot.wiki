# Raspberry Pi Hardware

## Assembling

We will start assembling our rover from its heart, from **Raspberry Pi**. I bought a [**Raspberry Pi 4** with 4GB of RAM](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/). In addition to **Raspberry Pi**, I bought an **aluminum alloy case**, **RTC DS3231** precision clock module and a memory card [**SanDisk Extreme 32Gb microSDXC UHS-I**](https://www.westerndigital.com/products/memory-cards/sandisk-extreme-uhs-i-microsd#SDSQXAF-032G-GN6MA).
![hardware-01-raspberry-pi-parts](https://github.com/VVakko/acmebot/assets/26070386/0eb3934e-fe9d-4033-bbd5-1995026d7b43)


## RTC module

After installing the **Raspberry Pi** in an aluminum case, the pad with GPIO header remains deep in the case and the **RTC module** does not reach the pins with its comb. Therefore, we have to use a small 5-pin header extender.
![hardware-03-usbbuddy-batteries](https://github.com/VVakko/acmebot/assets/26070386/e73c5385-76de-47ae-8c32-14f68f61c489)


## Power Converter

To power **Raspberry Pi**, a voltage of **5V/3A** must be used. At home, you can use the appropriate power supply. And for power supply outside the home, you can use **LiFePO4**/**LiPo** batteries with an appropriate power converter. As a power converter I use [**Powerwerx USBbuddy**](https://powerwerx.com/usbbuddy-powerpole-usb-converter-device-charger), it takes any voltage of **10-32V** at the input and gives stable **5V/3A** at the output. This power converter is used by me mainly at home, to power the **Raspberry Pi** from a low-voltage home network at **14.6V**, from which various radio equipment and six home computers **Intel NUC** are powered at my workplace. Now I use it temporarily, after the rover is assembled, it will not be used.
![hardware-02-raspberry-pi-assembled](https://github.com/VVakko/acmebot/assets/26070386/b70eafe7-67a7-4f80-94a4-85c1058b3be0)
