# `set-localsmtpfolder`

This command helps you test email delivery locally by writing outbound email messages to a folder instead of sending them through a live SMTP server.

The `set-localsmtpfolder` command toggles local SMTP pickup delivery for the current website. When local SMTP pickup delivery is not already configured, the command creates an `_SMTP` folder in the website root and updates `web.config` to write outbound email messages to that folder.

When local SMTP pickup delivery is already configured, running the command again removes the local SMTP pickup configuration from `web.config`. The `_SMTP` folder is left in place.

This is especially helpful for development, testing, troubleshooting, and staging websites where you want to inspect email messages without accidentally sending them.

**WARNING:** This command updates `web.config`. Your website may restart while the configuration change is applied.

## Added In Version

* [Upendo DNN Prompt v1.11.0](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/releases/tag/01.11.00)

## Command

| **Command**           | **Description**                                                                                              |
| --------------------- | ------------------------------------------------------------------------------------------------------------ |
| `set-localsmtpfolder` | Toggles local SMTP pickup delivery by updating `web.config` and using an `_SMTP` folder in the website root. |

## Arguments

This command does not have any flags or arguments.

| **Flag** | **Type** | **Default** | **Description**                                       |
| -------- | -------- | ----------- | ----------------------------------------------------- |
| None     | N/A      | N/A         | This command does not require any flags or arguments. |

## What It Does

When enabling local SMTP pickup delivery, this command will:

* Create an `_SMTP` folder in the website root if it does not already exist.
* Update `web.config` to use `SpecifiedPickupDirectory` delivery.
* Point the pickup directory to the `_SMTP` folder in the website root.
* Clear the application cache so the updated configuration can be used.

When restoring the setting, this command will:

* Remove the local SMTP pickup configuration from `web.config`.
* Leave the `_SMTP` folder in place.
* Clear the application cache so the updated configuration can be used.

## Examples

Enable local SMTP pickup delivery:

```bash
set-localsmtpfolder
```

Disable local SMTP pickup delivery:

```bash
set-localsmtpfolder
```

The command automatically decides whether to enable or restore the setting based on the current `web.config` values.

## Output

If local SMTP pickup delivery is enabled successfully, you'll see a message like below in the Prompt window.

```text
Local SMTP pickup delivery is now enabled. Email messages will be written to {folder path}. Your website may restart while the configuration change is applied.
```

If local SMTP pickup delivery was already enabled, the command removes the local SMTP pickup configuration and shows a message like below.

```text
Local SMTP pickup delivery was already configured, so the web.config entry has been removed. The _SMTP folder was left in place. Your website may restart while the configuration change is applied.
```

If any errors occur, the message below may be displayed.

```text
An error occurred. Please check the log files to find and resolve the issue.
```

## Additional Notes

This command is most useful on development, test, and staging websites.

Be careful when using this command on a production website. While local SMTP pickup delivery is enabled, email messages are written to the `_SMTP` folder instead of being sent through the normal SMTP delivery process.

This command does not delete the `_SMTP` folder when restoring the setting. This helps avoid accidentally deleting saved test email files.
