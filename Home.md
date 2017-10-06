# ASAS Wiki

Bash script that automates Nginx, PHP, MySQL, Bind9, vsFTPd, Mail Server(Postfix/Dovecot), and User/Domain setup in a couple minutes. For new/fresh servers, existing servers, and local servers (development IE Win 10 Hyper-V). Includes security and system tools for a safe and efficient server environment. [Full Details](https://github.com/GaalexxC/ASAS/wiki/About)

#### Release
Initial Release v2.10 in development

#### Dependencies
ASAS requires several applications to function properly such as:

- **Required** _whiptail_ (Bash GUI installed by default on most Debian based systems)
- **Required** _language-pack-en-base_ (Installed by default on most Debian based systems) (Ubuntu bug: ppa:ondrej/php repo 'LANG=en_US.UTF-8' bug::https://github.com/oerdnj/deb.sury.org/issues/56 is patched in script)
- **Required** _software-properties-common_ (apt repository manager for ppa:ondrej/php repo add)
- **Optional** _build-essential libpcre3 libpcre3-dev zlib1g-dev libxslt1-dev libgd-dev libgeoip-dev libperl-dev libssl-dev_ (Required for compiling Nginx with OpenSSL from source, only installed if using this option)

Dependencies will be installed by script automagically if applicable.
  
#### OS Compatibility
- **Ubuntu Server Images 14.x / 15.x / 16.x / 17.x (Fully tested)**
- **Debian (netinst as server) Images 8.x / 9.x (Fully tested)**
- _Although Ubuntu 16.10, 15.10, 15.04, and 14.10 have reached EOL status they are compatible only because they use the new apt binary but I strongly suggest not using these OS's in production environments_
- Incompatible for earlier Ubuntu/Debian versions because I am using the newer apt binary not available in prior releases.

#### Nginx Support
- Installer supports latest Nginx stable, mainline, and source builds

#### PHP Support
- Installer supports latest versions PHP 5.6, 7.0, and 7.1
- **_Removed PHP 5.4 and 5.5 (End of Life security support)_**

#### MySQL Support
- Installer supports latest stable/release versions Percona, MariaDB, and Oracle MySQL servers