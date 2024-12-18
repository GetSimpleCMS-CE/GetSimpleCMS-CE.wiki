## Page Backups

GetSimple creates a backup of every page every time you make a change. Currently, it only keeps one revision at a time. The way you can tell if a page has a backup is to check at the bottom of the Page Edit screen.

If a page backup is available, then you can either click that link, or head over to **Backups → Page Backups** and find the page title that you are looking for. Once you click into that page's backup, you are presented with a few actions you can perform:

If you click on “RESTORE”, then this page becomes the current page, and the current file becomes the backup. “DELETE” obviously deletes this backup, and leaves the current page intact.

## Website Archives

GetSimple will by default create ZIP archives required modules of all the important files within your installation directory. Starting with version 3.1, if your host does not support the creation of zip files, it will attempt to _tar.gz_ archives.

You can navigate to **Backups → Website Archives → Create New Archive Now**

To download a backup, click on it's Title (date).

Note: If you have trouble opening a backup, try downloading and using a different archive-program to open the archive such as [7zip](http://www.7-zip.org/)

## Manual Backups

Sometimes you don't have the ability to do a backup via the control panel as described above. Below are the list of folders that the backup zips up for you automatically. Making copies of these folders will give you a complete backup of your site.

     `/data/`
     `/plugins/`
     `/theme/ (although, really you only need your active theme)`

If you use a language file other than en_US.php, then you may want to also make a copy of the /admin/lang/xx_XX.php language file that you do use.

***

## How to Restore a Page Backup

Every time you save your edits on the "Page Edit" screen, a backup of the page is taken and copied over to the Backups tab. Only the latest backup of a page is saved. There are a couple ways to restore from a backup.

1. To restore the page immediately after a save, you can click on the 'Undo' link in the notification bar at the top of the page.

![undo-screenshot](https://github.com/user-attachments/assets/d531bf04-28ad-4a54-acb6-247b1ef0de63)

2. From the "Backup" tab, you can view all the available page backups. To view/delete/restore a particular backup, click into the backup, and all the controls are in the top-right.
  
![control-buttons-backup](https://github.com/user-attachments/assets/1f1c2864-8a77-46ba-ae29-fffce7720f54)