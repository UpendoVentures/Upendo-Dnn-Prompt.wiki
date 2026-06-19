# `set-rememberlogin`

This command helps configure longer login sessions for users who choose the Remember Login option.

The `set-rememberlogin` command toggles the `web.config` values used to keep remembered users logged in longer. When the longer values are not already configured, the command applies the matching XML merge file to extend the login timeout and persistent cookie timeout. When the longer values are already configured, running the command again restores the default timeout values.

This is helpful when site users are being logged out sooner than expected after choosing Remember Login.

**WARNING:** This command updates `web.config`. Your website may restart while the configuration change is applied.

## Added In Version

* [Upendo DNN Prompt v1.11.0](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/releases/tag/01.11.00)

## Command

| **Command**         | **Description**                                                                          |
| ------------------- | ---------------------------------------------------------------------------------------- |
| `set-rememberlogin` | Toggles the Remember Login timeout and persistent cookie timeout values in `web.config`. |

## Arguments

This command does not have any flags or arguments.

| **Flag** | **Type** | **Default** | **Description**                                       |
| -------- | -------- | ----------- | ----------------------------------------------------- |
| None     | N/A      | N/A         | This command does not require any flags or arguments. |

## What It Changes

When enabling longer Remember Login behavior, this command updates the following `web.config` values:

| **Setting**                                | **Enabled Value** | **Description**                                                         |
| ------------------------------------------ | ----------------: | ----------------------------------------------------------------------- |
| `system.web/authentication/forms/@timeout` |             `120` | Sets the forms authentication timeout to 120 minutes.                   |
| `appSettings/PersistentCookieTimeout`      |           `20160` | Sets the persistent cookie timeout to 20,160 minutes, which is 14 days. |

When restoring the default timeout values, this command restores the following values:

| **Setting**                                | **Default Value** |
| ------------------------------------------ | ----------------: |
| `system.web/authentication/forms/@timeout` |              `60` |
| `appSettings/PersistentCookieTimeout`      |               `0` |

## Examples

Enable longer Remember Login behavior:

```bash
set-rememberlogin
```

Restore the default Remember Login timeout values:

```bash
set-rememberlogin
```

The command automatically decides whether to enable or restore the setting based on the current `web.config` values.

## Output

If Remember Login is configured successfully, you'll see a message like below in the Prompt window.

```text
Remember Login is now configured to keep remembered users logged in longer. Your website may restart while the configuration change is applied.
```

If Remember Login was already configured for longer sessions, the command restores the default timeout values and shows a message like below.

```text
Remember Login was already configured for longer sessions, so the default timeout values have been restored. Your website may restart while the configuration change is applied.
```

If any errors occur, the message below may be displayed.

```text
An error occurred. Please check the log files to find and resolve the issue.
```

## Additional Notes

This command changes the timeout values that support the Remember Login behavior. It does not add a login form, redesign the login experience, or change unrelated authentication settings.

Because this command updates `web.config`, it is a good idea to confirm the site is working normally after the command runs.
