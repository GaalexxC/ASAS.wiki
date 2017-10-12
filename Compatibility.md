## ASAS Compatibility

 ASAS is compatible with all Debian and Ubuntu versions that support the new apt binary. For Ubuntu that support began with 14.x and Debian 8.x. The script is fully tested on these releases and their descendants. I will only support releases that are still supported via security updates by the maintainer although the script may still work on EOL (End of Life) releases it is not recommended to use these releases in any environment, upgrade dammit!

 ASAS is meant for server environments so make sure to use server images (Ubuntu) or Netinst as server (Debian) IE: no desktop environment or print server installed. Do not use graphical install for Debian not suitable for servers.

* **Ubuntu Support**
  * ~~Ubuntu 14.04.x~~ No longer supported (EOL Status)
  * Ubuntu 16.04
  * Ubuntu 17.04
  * **LIMITED!** Ubuntu 17.10 beta 2 (Nginx Source Compile Only! Nginx Stable and Mainline not compatible yet. Also the testing of this release is mostly in preparation for Ubuntu 18 so ASAS really isn't the tool for this beta as of yet)
  * _Ubuntu 18.04 will be supported once released @ Stable_
  * Ubuntu 16.10, 15.10, and 15.04, although compatible, have reached EOL status and I strongly suggest not using these OS's in any environments.
  * Releases before Ubuntu 14 do not support apt binary and therefore are incompatible.

More info on Ubuntu support and EOL can be found [here](https://wiki.ubuntu.com/Releases)

* **Debian Support**
  * Debian 8.x
  * Debian 9
  * Debian 9.1
  * _Future releases will be supported once released @ Stable_
  * Releases before Debian 8 do not support apt binary and therefore are incompatible.

More info on Debian support and EOL can be found [here](https://wiki.debian.org/DebianReleases)

 _I will not support, for modification, any release that has surpassed EOL status. If anyone would like to port or fork for other Debian based systems be my guest. if you MUST have this for an older release you can start by altering every instance of apt to apt-get, but its not worth the trouble believe me, just upgrade already._
