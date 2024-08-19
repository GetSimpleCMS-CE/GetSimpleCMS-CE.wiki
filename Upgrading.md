# Upgrading to the Latest Version of GetSimple CE

Note: In all versions, you can usually retain your old copies of the files gsconfig.php and .htaccess (especially for minor upgrades, meaning a version number change of less than 1). That's handy if those files contain your custom configs.

For major upgrades, their structure or content may be changed in the new version of GS, in which case you can't simply retain the old copies of gsconfig.php and .htaccess.

Check the release notes for the new version– it should indicate whether you need to replace those files with the new ones. If so, compare your old copies with the new ones. Compare paths, salts, rewrite base etc. Apply your custom configs the new files if necessary.
Upgrade 3.x to 3.x.x

[Backup your Site First!](https://github.com/GetSimpleCMS-CE/GetSimpleCMS-CE/wiki/Backup !!)

This is the normal upgrade procedure. Nothing needs to be uninstalled. [Download](https://getsimple-ce.ovh/download/) the new version then extract and ftp the new folders and files to your web server, overwriting the old ones. The simplest procedure is just to upload everything in the zip file to your site root, so that all the old files are overwritten.

If you don't want to overwrite everything because for instance you have customised or edited your old files or themes then the minimum you need to upload is the folder /admin/ and the file index.php .

After uploading open yoursite.com/admin to complete the upgrade.