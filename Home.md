# Welcome to the Edge_AI_Squirrel_Tracker wiki!

## Initial Parts List
* [Waterproof Electronics Box][Box Link]
  * Large, roomy box.  I plan to add a tripod mount to it eventually.
* [Raspberry Pi 3 B+ Board][Pi Link]
  * Didn't go with the Pi 4 because I don't want to deal with USB-C right now.  3 B+ should be powerful enough.
* [Intel Neural Compute Stick 2][VPU Link]
* [Raspberry Pi Camera Module v2][Camera Link]
  * I don't need IR, so sticking with the current "standard" Pi camera.
* [32GB MicroSDXC Memory Card][MemCard Link]
* [Universal Power Adapter][DCAdapter Link]
* [1 ft USB Extension Cable][USBCable Link]
* [Waterproof DC Adapter Plug][Plug Link]

[Box Link]: https://www.amazon.com/gp/product/B07CN22GBC/ref=ppx_yo_dt_b_asin_title_o01_s00?ie=UTF8&psc=1
[Pi Link]: https://www.amazon.com/gp/product/B07BDR5PDW/ref=ppx_yo_dt_b_asin_title_o01_s01?ie=UTF8&psc=1
[VPU Link]: https://www.amazon.com/gp/product/B07KT6361R/ref=ppx_od_dt_b_asin_title_s00?ie=UTF8&psc=1
[Camera Link]: https://www.amazon.com/gp/product/B01ER2SKFS/ref=ppx_yo_dt_b_asin_title_o01_s01?ie=UTF8&psc=1
[MemCard Link]: https://www.amazon.com/gp/product/B06XWN9Q99/ref=ppx_od_dt_b_asin_title_s01?ie=UTF8&psc=1
[DCAdapter Link]: https://www.amazon.com/gp/product/B01MT5WVCG/ref=ppx_yo_dt_b_asin_title_o01_s01?ie=UTF8&psc=1
[USBCable Link]: https://www.amazon.com/gp/product/B01M1KKJ7S/ref=ppx_yo_dt_b_asin_title_o01_s01?ie=UTF8&psc=1
[Plug Link]: https://www.amazon.com/gp/product/B081GX46T1/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&psc=1

### Future items
* Tripod Mounting Screw
* Simple mount that will work outdoors
* LiPo Battery

## Dev environment setup
My base working environment for development is on Windows 10 running Windows Subsystem for Linux (WSL) running Ubuntu 18.04LTS.  I'm using Anaconda to create a package management environment and for the use of Jupyter notebook.  The specifics of the environment libraries are listed below:
* Anaconda 4.8.1
* OpenVINO 2019.3.376
* Linux Desktop Environment for graphic elements ([see website for instructions](https://www.makeuseof.com/tag/linux-desktop-windows-subsystem/))
  * [VcXsrv Windows X Server utility 1.20.6](https://sourceforge.net/projects/vcxsrv/files/latest/download") - Windows X-Server
  * lxde current repository build - Linux XDE - NOTE:  This is probably not necessary, and I will likely remove it later.  The key for functionality is the X-Server and the command to connect to that server from the bash shell.
* Within conda "OpenVINO" environment:
  * __NOTE__: Except for 'pip' all installs were done using pip
  * __ALSO NOTE__: Version numbers in __bold__ are __downgraded__ versions as required by OpenVINO build, otherwise current version is listed as of approximately 1 Feb 2020
  * pip 20.0.2 as conda install
  * Python __3.6__
  * jupyter (core: 4.6.1, notebook: 6.0.3)
  * numpy 1.18.1
  * networkx 2.4
  * tensorflow __2.0.0__
  * setuptools 45.1.0




