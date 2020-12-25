# ASAS Wiki

![Nginx Compiler](https://www.devcu.com/mediasrc/asascompile.PNG?V=1.4)

Bash script that automates Nginx, PHP, MySQL, Bind9, vsFTPd, Mail Server(Postfix/Dovecot), and User/Domain setup in a couple minutes. For new/fresh servers, existing servers, and local servers (development IE Win 10 Hyper-V). Includes security and system tools for a safe and efficient server environment. [Full Details](https://github.com/GaalexxC/ASAS/wiki/About)

#### Version
Initial Release v2.10.1240 in development

#### Dependencies
ASAS requires several small applications to function properly. I tried my best to make this a no install dependent script and for the most part it is unless you use the compile Nginx from source option, no choice but to install the build-essential/gcc family of applications to achieve this.

Further info on the requirements can be found [here](https://github.com/GaalexxC/ASAS/wiki/Requirements)
  
#### OS Compatibility *Updated 08/09/2020*
- **Ubuntu Server Images 18.x / 19.x / 20.x (Fully tested)**
- **Debian (netinst as server) Images 9.x / 10.x (Fully tested)**

Further info on compatibility can be found [here](https://github.com/GaalexxC/ASAS/wiki/Compatibility)

#### Nginx Support *Updated 08/09/2020*
- Installer supports latest Nginx stable, mainline, and source builds
   - nginx-1.19.6
   - openssl-1.1.1i

#### PHP Support *Updated 08/09/2020*
- Installer supports latest versions PHP 7.4, 7.3, and 7.2
- _**New**_ PHP 7.4 support as of  02/20/2020* (php-mcrypt deprecated and not installed by default)
- _**PHP 7.0 and 7.1 removed as PHP 7.2+ should be in standard production use now as of 02/20/2020**_

#### MySQL Support *Updated 08/09/2020*
- Installer supports latest stable/release versions Percona MySQL 8x, MariaDB 10.5, and Oracle MySQL 8x servers