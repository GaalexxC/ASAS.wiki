# ASAS Wiki

![Nginx Compiler](https://devcu.com/assets/images/nginxbuild.PNG)

Bash script that automates Nginx, PHP, MySQL, Bind9, vsFTPd, Mail Server(Postfix/Dovecot), and User/Domain setup in a couple minutes. For new/fresh servers, existing servers, and local servers (development IE Win 10 Hyper-V). Includes security and system tools for a safe and efficient server environment. [Full Details](https://github.com/GaalexxC/ASAS/wiki/About)

#### Version
Initial Release v2.10.1240 in development

#### Dependencies
ASAS requires several small applications to function properly. I tried my best to make this a no install dependent script and for the most part it is unless you use the compile Nginx from source option, no choice but to install the build-essential/gcc family of applications to achieve this.

Further info on the requirements can be found [here](https://github.com/GaalexxC/ASAS/wiki/Requirements)
  
#### OS Compatibility *Updated 05/04/18*
- **Ubuntu Server Images 16.x / 17.x / 18.x (Fully tested)**
- **Debian (netinst as server) Images 8.x / 9.x (Fully tested)**

Further info on compatibility can be found [here](https://github.com/GaalexxC/ASAS/wiki/Compatibility)

#### Nginx Support *Updated 04/28/19*
- Installer supports latest Nginx stable, mainline, and source builds
   - nginx-1.15.12
   - openssl-1.1.1b

#### PHP Support *Updated 12/28/17*
- Installer supports latest versions PHP 7.0, 7.1, and 7.2
- _**New**_ PHP 7.2 support as of 11/08/17 (php7.2-mcrypt deprecated and not installed by default)
- **_PHP 5.6 removed as PHP 7.x should be in standard production use now as of 11/08/17_**

#### MySQL Support *Updated 03/25/19*
- Installer supports latest stable/release versions Percona, MariaDB, and Oracle MySQL servers