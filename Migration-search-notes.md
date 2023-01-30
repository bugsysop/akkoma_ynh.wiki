Sample migration  
https://github.com/YunoHost-Apps/vaultwarden_ynh

>Migrate from Bitwarden

>This package handle the migration from Bitwarden to Vaultwarden. For that, you will have to upgrade your Bitwarden application with this repository. This can only be done from the command-line interface - e.g. through SSH. Once you're connected, you simply have to execute the following:

```sudo yunohost app upgrade bitwarden -u https://github.com/YunoHost-Apps/vaultwarden_ynh --debug```

>The `--debug` option will let you see the full output...

According migration script  
https://github.com/YunoHost-Apps/vaultwarden_ynh/blob/master/scripts/ynh_handle_app_migration