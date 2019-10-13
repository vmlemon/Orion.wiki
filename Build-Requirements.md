# FreeBSD
To build Orion, on a new FreeBSD installation, it is necessary to install AutoMake, AutoConf, BASH, GCC, GMake, Git, and Python 2.7, and their dependencies. Using ```pkg install``` will provide binary versions of these, with their dependencies resolved. 

At this time, the default BSD Make cannot be used to build Orion, the Makefiles require several BASH-specific features, in order to work, and ```make menuconfig``` won't work with Python 3.