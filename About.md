## What is ASAS?

ASAS is a compilation of bash scripts I have used for nearly 2 decades to administer my Debian based boxes. I prefer Ubuntu but have used Debian from time to time and decided to make this script available for Debian users as well. Its very easy to use, requires minimal knowledge as everything is pretty much done for you so the script is good for seasoned sysadmins as well as novices.

There are many of these type scripts out there but from what I can find this is the only one that does the following:
- Installs application w/ dependencies if applicable
- Completely configures application with latest optimal settings
- Configures application with the latest security enhancements
- Creates all application directories and files where applicable
- Sets proper permissions (chown/chmod) on all files and directories
- Cleans up after itself leaving system uncluttered

The script is so complete that you can add a new user/domain (using script) and go directly to the site and start developing/building with no additional configuring needed. I made sure everything is covered for immediate access to the your web whether its in production or a development server. There may others out there but I haven't found another script that makes this claim and accomplishes this. Anyone can bash script _apt install Nginx_ but all the other stuff is what is meaningful and most important.

#### Main Menu
* Nginx Installer (Stable/Mainline/Compiled)
   * Nginx Latest Mainline (Recommended)
   * Nginx Latest Stable
   * Build Nginx source with Openssl
   * Remove Nginx (Preserves Configurations
   * Purge Nginx (Wipe Clean)
   * Clean Source Build (Archives Configurations
   * Generate 2048bit Diffie-Hellman (Required for Nginx SSL/TLS)

* PHP Installer (PHP5 - PHP7)
   * PHP 7.1
   * PHP 7.0 (Recommended)
   * PHP 5.6
   * Configure and Secure PHP.ini (Recommended)
   * Remove PHP (Preserves Configurations)
   * Purge PHP (Wipe Clean)

* MySQL Installer (Percona-MariaDB-Oracle)
* Bind9 DNS Installer (Configure-Secure)
* vsFTPd Installer (Configure-Secure)
* Mail Server Installer (Postfix-Dovecot)
* Web User & Domain Setup
* Security Tools
* System Tools
-
-
-
--
-