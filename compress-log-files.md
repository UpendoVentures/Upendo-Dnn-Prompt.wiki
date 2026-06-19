# `compress-log-files`

This command helps reduce the size of physical log files and keeps server resources optimized. The `compress-log-files` command compresses eligible log files from the `/Portals/_default/Logs/` directory, focusing on log files from the prior month.

When matching prior-month log files, the command now checks multiple signals:

* File creation date
* File last write date
* Date patterns found in known log file names

This makes the command more reliable when log files have been copied, restored, extracted, moved, or otherwise changed in a way that updates the file system dates.

If matching files are found, the command archives them into a zip file named `Logs-YYYYmm.zip`, where `YYYY` is the year and `mm` is the two-digit month.

The logic includes complementary log files, such as installation and failure logs, when they exist. After the matching files are successfully archived, failure log files are cleaned up.

There is also a complementary scheduled job that is automatically installed and configured for you. This makes the command only necessary when the scheduled job is disabled, fails, or you need to run the compression process on demand.

## Added In Version

* [Upendo DNN Prompt v1.9.0](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/releases/tag/01.09.00)
* [Upendo DNN Prompt v1.9.1](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/releases/tag/01.09.01) (`--scheduler` flag)
* [Upendo DNN Prompt v1.11.0](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/releases/tag/01.11.00) (improved prior-month log file matching)

## Command

| **Command**          | **Description**                                                                        |
| -------------------- | -------------------------------------------------------------------------------------- |
| `compress-log-files` | Archives eligible prior-month physical log files on the server into a single zip file. |

## Arguments

The flags below can help you determine exactly how to use this prompt.

| **Flag**      | **Type** | **Default** | **Description**                                                                                                                                                                                                                |
| ------------- | -------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `--scheduler` | String   | `(none)`    | Toggles the underlying scheduled job. Use `enable` to create or enable the scheduled job. Use `disable` to create or disable the scheduled job. In both cases, the scheduled job will be created if it does not already exist. |

## Examples

Run the log compression process on demand:

```bash
compress-log-files
```

Enable the scheduled job:

```bash
compress-log-files --scheduler enable
```

Disable the scheduled job:

```bash
compress-log-files --scheduler disable
```

## Output

If successful, you'll see a message like below in the Prompt window.

```text
Log compression job executed successfully.
```

If no matching files are found, the command will return a clearer message explaining that there were no eligible prior-month log files to archive.

![410276975-2db7d6c6-0630-437c-a6ee-f82bf7efeb69](https://github.com/user-attachments/assets/793cd17c-7293-4ba6-819c-95db12633d22)

![410276907-95217f30-b0ef-4997-9f10-0a446e97c18a](https://github.com/user-attachments/assets/336223fa-b579-4001-aa3d-4f38fcbe44c1)

If any errors occur, the message below may be displayed.

```text
An error occurred. Please check the log files to find and resolve the issue.
```

## Additional Notes

Earlier versions primarily relied on file system dates when deciding which log files belonged to the prior month. Beginning with version `01.11.00`, the command also checks known log file name date patterns. This helps prevent valid log files from being skipped when files are copied, restored from backup, extracted from an archive, or moved between folders.
