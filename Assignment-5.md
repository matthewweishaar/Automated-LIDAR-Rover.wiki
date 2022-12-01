# Installing Ubuntu 20.04 onto the Jetson Nano
## Pre-installation

Most Jetson Nano devices start off with Ubuntu 18.04 installed. If you currently do, follow [this](https://qengineering.eu/install-ubuntu-20.04-on-jetson-nano.html) guide on how to upgrade from 18.04 to 20.04.

If you are starting fresh, then all you need is a 64GB MicroSD card and the ability to read and write to the MicroSD.

(32GB is the minimum, but the 20.04 file unpacks to 31.3GB which is slightly higher than the 31GB available as open space on 32GB cards)

Download the image from here:
```
https://github.com/Qengineering/Jetson-Nano-Ubuntu-20-image
```

Once that is finished flash the image to the MicroSD card using [Imager](https://www.raspberrypi.com/software/) or [balenaEtcher](https://www.balena.io/etcher/).

imageIMAGER_INSTALL

Select the file JetsonNanoUb20_2.img.xz (Do not unpack, flash program will do that for you) and select the MicroSD for installation. 

imageFLASHING

This will take about 30 minutes.