# `disable-adminmessage`  

When building a website or extension, admin messages can be a major distraction, especially when you're working without sufficient permissions. This command allows you to disable the DNN admin message feature across all modules of the site, making it more convenient for developers and testers.

This command does not require any parameters and will apply the setting to all modules within the portal by updating the `hideadminborder` setting in `ModuleSettings` to `True`.

## Added In Version  

- [Upendo DNN Prompt v1.10.00](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/releases/tag/01.10.00)  

## Command 

| **Command**             | **Description**                                                                                     |
|--------------------------|-----------------------------------------------------------------------------------------------------|
| `disable-adminmessage`   | Disables the DNN admin message by updating the `hideadminborder` setting to `True` across all modules in the site. This setting is applied in `ModuleSettings` for each module. |

## Arguments  
This command does not have any flags or parameters at this time.

## Output  
**If successful, you will see a message indicating how many modules were updated.**
```bash  
Successfully updated 100 modules to hide the admin message. 
```  

**No Updates Needed**:  
```bash
Successfully updated 0 modules to hide the admin message.
```

## Additional Notes   
- This command works by checking each module for the presence of the `hideadminborder` setting in `ModuleSettings`. If the setting is not present or is not set to `True`, it will update the module with the correct value.

### Screenshots  

Below is an example of the success message displayed after running the command:

![image](https://github.com/user-attachments/assets/c22c9736-93b1-4171-be8b-c6f51e1f0dff)
