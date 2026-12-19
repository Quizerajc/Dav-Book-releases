# Dav Book privacy policy

Last updated: 19 December 2026

Dav Book is a desktop bookkeeping app for Windows. This policy explains what it does with information.

## What Dav Book stores

Dav Book stores the shop's records on the computer where it is installed: sales, purchases, expenses,
stock, customers and suppliers, debts, cash, owner money, user accounts and an activity log.
These records are encrypted. They can only be opened with a Dav Book password or the recovery key.

## Google Drive

Connecting Google Drive is optional and only an admin can do it. When it is connected, Dav Book:

- uses Google sign-in, in your web browser, to get permission to your Google Drive;
- asks only for the `drive.file` permission, which lets it see and change only the files Dav Book itself
  created, never your other files;
- uploads an encrypted backup of the shop's records to a "Dav Book" folder in your Drive, and reads it
  back when you restore on another computer.

The backup is encrypted before it leaves the computer. Google cannot read the records, and neither can
anyone else without a Dav Book password or the recovery key.

The Google sign-in token is stored on the computer, encrypted. To disconnect, click "Disconnect Google Drive"
in Dav Book, or remove Dav Book from https://myaccount.google.com/permissions.

Dav Book's use of information received from Google APIs follows the
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
including the Limited Use requirements.

## What Dav Book does not do

- It has no server of its own, and it sends no records anywhere except your own Google Drive.
- It does not collect analytics, does not track you, does not show ads, and does not sell or share data.
- The only other connection it makes is to GitHub, to check for and download Dav Book updates.

## Deleting data

Uninstalling Dav Book leaves the records on the computer, so they are not lost by mistake. To delete them,
delete the folder `%APPDATA%\Dav Book`. Backups in Google Drive can be deleted from Google Drive.

## Contact

Questions about this policy: open an issue at https://github.com/Quizerajc/Dav-Book-releases/issues
