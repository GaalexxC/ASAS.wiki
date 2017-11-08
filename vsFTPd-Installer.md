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

This installs vsFTPd via apt it also creates a backup of the maintainers vsftpd.conf and replaces it with our optimized version. We simply add additional security/optimization settings otherwise it is identical to maintainers.


### Configure vsFTPd Settings

This installs vsFTPd via apt it also creates a backup of the maintainers vsftpd.conf and replaces it with our optimized version. We simply add additional security/optimization settings otherwise it is identical to maintainers.

### Backup Config

This installs vsFTPd via apt it also creates a backup of the maintainers vsftpd.conf and replaces it with our optimized version. We simply add additional security/optimization settings otherwise it is identical to maintainers.

### Remove vsFTPd

This removes the vsFTPd application from system but preserves vsftpd.conf and logs, as well as application service files and some other leftovers.if using this option you can reinstall vsFTPd and it will use your prior vsftpd.conf settings.

### Purge vsFTPd

This wipes vsFTPd clean from system, no config files saved, logs deleted, as well as all application files. Use the backup config option to create vsftpd.conf backup before purging if you want your last config.

### Return to Main Menu

Returns to main ASAS menu