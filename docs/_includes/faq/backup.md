### Backups - How to be safe?

Backing up your Final Cut Pro project files is crucial to prevent losing your work. Here are a few ways you can do this:

1. **Library Backups:** Final Cut Pro’s [automatic backups](https://support.apple.com/guide/final-cut-pro/ver85d95b8a9/mac) save the library database only. You can reopen an edit and still have missing clips. Back up the original media separately. The default backup folder is **Movies/Final Cut Pro Backups**. You can adjust how often these backups are made using [CommandPost](/ecosystem/tools/#commandpost).
2. **Duplicate Libraries:** To manually back up your work, you can duplicate your library in Finder and zip it. - as long as you store all Media outside the library.(see below) 
3. **External Drive:** You can also manually copy the library to an external hard drive or another secure location. Simply drag the library file in Finder to your backup location.
4. **Time Machine:** Check that Time Machine backs up the library and any folders where you keep external media. For a spot check, open an external media folder in Finder, [browse a backup](https://support.apple.com/guide/mac-help/restore-files-mh11422/mac) made after the import and look for a known clip. You can check without clicking **Restore**.
5. **Cloud Storage:** You can also use a cloud storage service like iCloud, Google Drive, or Dropbox for backups. Note that video files can be quite large, and you'll need enough storage space in your cloud service to accommodate them.
6. **Use Third party tools** that provide different back-up features, for example:
    - Postlab for advanced Library Management and remote collaboration
    - Arctic to display and manage libraries on connected and disconnected drives
    - PostSync for backing up your preferences
   
   Find these and more in our [Tools](https://fcp.cafe/ecosystem/tools/) section

Remember to keep your backup drives or locations secure and check them regularly to make sure the backups are being performed correctly.

Before you perform any major edits or changes to a project, it's a good idea to create a backup. That way, if something goes wrong, you can go back to the backup version.

Also, keep in mind that Final Cut Pro libraries might only contain references to your media files if you're keeping your media external to the library, so it's important to also back up your media files.

keeping your Media outside the library: 
* go to settings > import > leave files in place. It's mandatory to check this setting from time to time.
* go to Library Properties > Storage Locations > Modify Settings, then 
* route Media into a folder of your choice. This creates Final Cut Original, ...Optimized, and Proxy Media Folders eventually. Only the ...Original folder shouldn't be deleted in any situation to avoid media-loss.
* leave Motion Content in Motion templates folder
* route Cache into a folder of your choice. This folder can be deleted at any time to free up disk-space.
* Check **Backups** in [Storage Locations](https://support.apple.com/guide/final-cut-pro/ver7db6ffe77/mac) to see where this library saves its database backups. If your library is on your desktop, consider keeping those backups on a separate drive.
