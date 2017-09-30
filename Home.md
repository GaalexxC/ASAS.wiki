# ASAS Wiki

Bash script that automates Nginx, PHP, MySQL, Bind9 DNS, vsFTPd, Mail Server(Postfix/Dovecot), PHP-FPM Setup and User/Domain setup in a couple minutes. For new/fresh servers, existing servers, and local servers (development). Can be used to add new users / domains and home / application directory structures anytime. Includes security and system tools for a safe and efficient server environment.

#### Dependencies
ASAS requires several small applications to function properly such as:

- whiptail (Bash GUI installed by default on most Debian based systems) **Required**
- language-pack-en-base (Installed by default on most Debian based systems) (Ubuntu bug: ppa:ondrej/phprepo 'LANG=en_US.UTF-8' bug::https://github.com/oerdnj/deb.sury.org/issues/56 is addressed in script) **Required**
- software-properties-common (apt repository manager) **Required**
- build-essential libpcre3 libpcre3-dev zlib1g-dev libxslt1-dev libgd-dev libgeoip-dev libperl-dev libssl-dev (Required for compiling Nginx with OpenSSL from source, only installed if using this option)

Dependencies will be installed by script automagically if applicable.
  
#### OS Compatibility
- Ubuntu Server 14.04 / 15.10 / 16.04 / 16.10 / 17.04 / 17.10
- Debian 8, 9
- **Removed Ubuntu Server 12.04 (End of Life support)**

#### PHP Support
- Installer supports PHP 5.6, 7.0, and 7.1
- **Removed PHP 5.4 and 5.5 (End of Life security support)**