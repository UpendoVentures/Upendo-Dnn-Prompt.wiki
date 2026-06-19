Welcome to the Upendo-Dnn-Prompt wiki!

The Upendo Prompt extension is a useful utility to add several helpful commands to your DNN-based website. They are all aimed at saving time, reducing human error, and keeping your DNN instance clean.

See the video below for a quick demo of how it works!

# Prompt Commands

This extension for DNN installs the following commands in your DNN site.

| **Command**                                        | **Description**                                                                                                          |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| [`apply-roles`](apply-roles)                       | Quickly applies **View** and **Edit** permissions across pages for a specific role, helping keep permissions consistent. |
| [`compress-log-files`](compress-log-files)         | Compresses prior-month log files into a single archive to help keep the server clean and reduce disk usage.              |
| [`delete-demousers`](delete-demousers)             | Deletes the demo user accounts created by `set-demousers`, making cleanup faster after demos or testing.                 |
| [`delete-packages`](delete-packages)               | Deletes saved extension package files from the website to help reclaim disk space.                                       |
| [`delete-tempfolder`](delete-tempfolder)           | Deletes the `/Install/Temp/` folder to help resolve or prevent extension installation issues.                            |
| [`delete-testusers`](delete-testusers)             | Deletes the test user accounts created by `set-testusers`, making development cleanup faster and safer.                  |
| [`disable-adminmessage`](disable-adminmessage)     | Disables the admin message setting across modules to reduce visual clutter for administrators and testers.               |
| [`impersonate`](impersonate)                       | Allows authorized users to impersonate another user account for troubleshooting and support.                             |
| [`list-availablepackages`](list-availablepackages) | Lists extension packages waiting in install folders so you can review them before upgrades or maintenance.               |
| [`list-debug`](list-debug)                         | Shows whether debugging is enabled in key configuration areas so you can quickly spot performance or logging concerns.   |
| [`list-packages`](list-packages)                   | Lists saved extension packages so you can review what package files exist before deciding whether to delete them.        |
| [`list-themes`](list-themes)                       | Lists themes currently used by pages, modules, and site settings to help with cleanup and theme audits.                  |
| [`password-reset`](password-reset)                 | Forces one or more user accounts to reset their password the next time they log in.                                      |
| [`set-captcha`](set-captcha)                       | Toggles the login CAPTCHA setting to help adjust security and usability during setup or troubleshooting.                 |
| [`set-debug`](set-debug)                           | Toggles debugging settings across the site, `web.config`, and logging configuration for troubleshooting.                 |
| [`set-demousers`](set-demousers)                   | Creates demo user accounts so you can quickly build out realistic demo or training scenarios.                            |
| [`set-largefileupload`](set-largefileupload)       | Toggles larger upload limits so administrators can install larger extension packages without manual `web.config` edits.  |
| [`set-localsmtpfolder`](set-localsmtpfolder)       | Toggles local SMTP pickup delivery using an `_SMTP` folder, making email testing safer on development or staging sites.  |
| [`set-popups`](set-popups)                         | Enables or disables popup editing behavior for the current site or all sites.                                            |
| [`set-rememberlogin`](set-rememberlogin)           | Toggles longer Remember Login timeout values so remembered users can stay logged in longer.                              |
| [`set-testusers`](set-testusers)                   | Creates test user accounts in bulk, helping developers and testers quickly populate a site with sample users.            |

## Video: How to Use DNN Prompt  

[![Video: How to Use DNN Prompt](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/blob/main/Assets/youtube-video-thumbnail-202203281628.png)](https://www.youtube.com/watch?v=ToEBjbpoFSE&list=PLojRGd54eWTiK-0y8o5EBYVcCY2yzhTZk)  