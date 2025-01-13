# `apply-roles`  
When building and maintaining a DNN-based website, it's often useful to create and use a security role that helps empower someone to have nearly Administrator permissions, but not quite.  In this case, you can create and apply a new security role named `Site Admin` and apply it to all pages in the site. 

## Added In Version  

- [Upendo DNN Prompt v1.8.0](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/releases/tag/01.08.00)  

## Command 

| **Command**  | **Description**                                                                                     |
|--------------|-----------------------------------------------------------------------------------------------------|
| `apply-roles` | This command is used to assign `Edit` and `View` permissions to all pages in a specified portal for a given role. It's useful for ensuring consistent permissions across all pages of the portal. |

## Arguments  
The flags below can help you determine exactly how to use this prompt.  

| **Flag**  | **Type** | **Default** | **Description**                                                                                                                      |
|-----------|----------|-------------|--------------------------------------------------------------------------------------------------------------------------------------|
| `--portalid`  | Integer   | (none)     | The --portalId flag specifies the portal ID where the roles will be applied. |
| `--rolename`  | String   | `Site Admin`     | If specified, the name of the role you wish to create, otherwise it will use the default. |

## Output  
If successful, you will see a confirmation message for each page, indicating that the permissions were applied correctly.  

Success Example:  
```bash  
Successfully applied "Site Admin" role to all pages in portal 1.  
```  

Failure Example:  
```bash  
Error applying role "Site Admin" in portal 1. 
```  

(__if this happens, check the Admin Log to see why, or run [`set-debug`](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/wiki/set-debug) and then check the Log4NET log file for more details.__)  

## Additional Notes   
None.  

### Screenshots  

**Example: Command Use**  
![upendo-prompt-applyroles](https://github.com/user-attachments/assets/44a1c86b-cd08-42e6-be3b-754a3d692022)

**Example: Help**  
![upendo-prompt-applyroles-help-output](https://github.com/user-attachments/assets/7fc5ff24-d674-4668-8602-f1ce50ac16b3)  

**Example: Success**  
![upendo-prompt-applyroles-success-output](https://github.com/user-attachments/assets/64338bb6-ee2a-47f6-b801-71da1b4db8ef)  

**Example: New Role Created & Applied**  
![upendo-prompt-applyroles-new-role-applied](https://github.com/user-attachments/assets/9df54828-21e9-4a36-a209-36459ea16266)  
