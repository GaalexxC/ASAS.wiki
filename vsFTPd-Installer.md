#### ASAS uses [vsFTPd](https://security.appspot.com/vsftpd.html) for its FTP server.

- Main Menu
   - [Install vsFTPd](#install-vsftpd)
   - [Configure vsFTPd Settings](#configure-vsftpd-settings)
   - [Backup Config (vsftpd.conf)](#backup-config)
   - [Remove vsFTPd (Config Saved)](#remove-vsftpd)
   - [Purge vsFTPd (Wipe Clean)](#purge-vsftpd)
   - [Return to Main Menu](#return-to-main-menu)
   - Exit

### Install vsFTPd

This installs vsFTPd via apt it also creates a backup of the maintainers vsftpd.conf and replaces it with our optimized version. We simply add additional security/optimization settings otherwise it is identical to maintainers. vsftpd.conf is updated with new releases, if applicable, staying in line with new efficiency and/or security settings.

### Configure vsFTPd Settings

Basic vsFTPd settings that admin can edit/change from installer. I plan to add some more in future.
Edit /etc/vsftpd.conf manually for extended options in the meantime especially SSL settings.

By default we enabled IPv4 listen only but this can be edited simply by enabling via Enable IPv6 Listen. When IPv6 enabled it will listen on both IPv4 and IPv6.

* Server Listening Port (Default:23452)
* IPv4 Listen Address (Default:None)
* Enable IPv6 Listen (Default:Disabled)
* IPv6 Listen Address (Default:None)
* Show/Hide dot(.) Files (Default:Hidden)
* Enable Anonymous FTP (Default:Disabled)
* Enable SSL (Default:Disabled)
* Set SSL Cert path
* Set SSL Key path

### Backup Config

Create a backup of vsftpd.conf useful after configuring/changing settings or when deciding to purge vsFTPd. Backup will be placed in the scripts /backups directory (created if doesn't exist).

### Remove vsFTPd

This removes the vsFTPd application from system but preserves vsftpd.conf and logs, as well as application service files and some other leftovers. If using this option you can reinstall vsFTPd and it will use your prior vsftpd.conf settings.

### Purge vsFTPd

This wipes vsFTPd clean from system, no config files saved, logs deleted, as well as all application files. Use the backup config option to create vsftpd.conf backup before purging if you want your last config.

### Return to Main Menu

Returns to main ASAS menu