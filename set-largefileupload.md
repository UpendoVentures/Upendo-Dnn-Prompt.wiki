# `set-largefileupload`

This command helps you temporarily support larger extension package uploads without manually editing `web.config`.

The `set-largefileupload` command toggles the upload limits needed to install larger extension packages. When large extension uploads are not already supported, the command applies the matching XML merge file to increase the upload limits. When large extension uploads are already supported, running the command again restores the default upload limits.

This is especially helpful when you need to install or upgrade an extension package that is larger than the normal upload limits.

**WARNING:** This command updates `web.config`. Your website may restart while the configuration change is applied.

## Added In Version

* [Upendo DNN Prompt v1.11.0](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/releases/tag/01.11.00)

## Command

| **Command**           | **Description**                                                                                     |
| --------------------- | --------------------------------------------------------------------------------------------------- |
| `set-largefileupload` | Toggles support for installing larger extension packages by updating upload limits in `web.config`. |

## Arguments

This command does not have any flags or arguments.

| **Flag** | **Type** | **Default** | **Description**                                       |
| -------- | -------- | ----------- | ----------------------------------------------------- |
| None     | N/A      | N/A         | This command does not require any flags or arguments. |

## What It Changes

When enabling larger extension uploads, this command updates the following `web.config` values:

| **Setting**                                                                         | **Large Upload Value** | **Description**                                                |
| ----------------------------------------------------------------------------------- | ---------------------: | -------------------------------------------------------------- |
| `system.web/httpRuntime/@maxRequestLength`                                          |               `153600` | Allows requests up to 150 MB. This value is measured in KB.    |
| `system.webServer/security/requestFiltering/requestLimits/@maxAllowedContentLength` |            `157286400` | Allows requests up to 150 MB. This value is measured in bytes. |

When restoring the default upload limits, this command restores the following values:

| **Setting**                                                                         | **Default Value** |
| ----------------------------------------------------------------------------------- | ----------------: |
| `system.web/httpRuntime/@maxRequestLength`                                          |           `28672` |
| `system.webServer/security/requestFiltering/requestLimits/@maxAllowedContentLength` |        `29360128` |

## Examples

Enable support for larger extension uploads:

```bash
set-largefileupload
```

Restore the default upload limits:

```bash
set-largefileupload
```

The command automatically decides whether to enable or restore the setting based on the current `web.config` values.

## Output

If larger extension uploads are enabled successfully, you'll see a message like below in the Prompt window.

```text
Large extension uploads are now supported. The upload limits have been increased to allow extension packages up to 150 MB. Your website may restart while the configuration change is applied.
```

If larger extension uploads were already enabled, the command restores the default upload limits and shows a message like below.

```text
Large extension uploads were already supported, so the default upload limits have been restored. Your website may restart while the configuration change is applied.
```

If any errors occur, the message below may be displayed.

```text
An error occurred. Please check the log files to find and resolve the issue.
```

## Additional Notes

This command is intended to help with temporary extension installation needs. After installing the larger package, run the command again to restore the default upload limits unless you intentionally want to keep larger upload support enabled.

Because this command updates `web.config`, it is a good idea to confirm the site is working normally after the command runs.
