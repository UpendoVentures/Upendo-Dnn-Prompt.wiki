# `password-reset`  
DNN has a built-in command which is similar, `reset-password`.  This command is intentionally different, having been built for a specific client project.  

In this case, `password-reset` does things a bit differently.  Both commands allow you to specify user account(s) which you want to mark to force their password to be reset.  This command has more options to do this for the entire DNN instance, an entire (but specific) site, by their user ID, or a role ID.  In all cases, this command will notify the end-users.  The built-in DNN command supplies this as another optional flag.  

This command also will log the action to the event log, as seen in the example below.  

```bash  
{0} has chosen to require changed password(s) for: Scope ({1}), UserID ({2}), RoleID ({3}), PortalID ({4}).  
```  

## Added In Version  

- [Upendo DNN Prompt v1.7.0](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/releases/tag/01.07.00)  

## Command 

| **Command**  | **Description**                                                                                     |
|--------------|-----------------------------------------------------------------------------------------------------|
| `password-reset` | Updates the specified user accounts to force them to reset their password the next time they log in. |

## Arguments  
The flags below can help you determine exactly how to use this prompt.  

NOTE: In all cases, you are only meant to **use ONE command at a time**.  

| **Flag**  | **Type** | **Default** | **Description**                                                                                                                      |
|-----------|----------|-------------|--------------------------------------------------------------------------------------------------------------------------------------|
| `--scope`  | String  | (`current`|`all`)     | Specify to mark all users in the DNN instance (all sites) or the current site to change their password. |
| `--portalid`  | Integer   | (_no default_)     | Enter a valid ID number for the site you wish to have all user accounts change their password. |
| `--roleid`  | Integer   | (_no default_)     | Enter a valid ID number for the security role you wish to have all user accounts change their password. |
| `--userid`  | Integer   | (_no default_)     | Enter a valid ID number for the user account you wish to force to change their password. |

## Output  
If successful, you should see a message stating so.  

Command Success:  
```bash  
Your request to reset the password for the specified user accounts was successful. Each user account will be prompted to change their password the next time they log in.   
```  

If you attempt to use a combination of the flags, you'll see the message below.  
```bash  
The scope can only be 'all' or 'current'. If you want to use the other parameters, please choose only one to use at a time (e.g., UserID, RoleID, PortalID).   
```

Invalid Site (Portal) ID:  
```bash  
No website was found matching your query. Please check the PortalID entered for accuracy and try again.
```  

Invalid Security Role ID:  
```bash  
No security role was found matching your query. Please check the RoleID entered for accuracy and try again.  
```  

Invalid User ID:  
```bash  
No user account was found matching your query. Please check the UserID entered for accuracy and try again.  
```  

## Additional Notes   
None at this time.  

### Screenshots  
![upendoventures-prompt-reset-password-success-example](https://github.com/user-attachments/assets/71368c89-3a52-4f5c-8262-be4f2152c727)

![upendoventures-prompt-reset-password-success-roleid](https://github.com/user-attachments/assets/38d6bfb6-e748-46ea-8685-838284e529cb)

![upendoventures-prompt-reset-password-success-portalid](https://github.com/user-attachments/assets/8b89fd3b-c86b-42fb-aa7f-33354fabaad7)

![upendoventures-prompt-reset-password-success-scope](https://github.com/user-attachments/assets/25398ebe-a662-4efa-8e18-289f38b28a98)

![upendoventures-prompt-reset-password-success-scope-02](https://github.com/user-attachments/assets/bd5b85b4-3241-415f-9947-e1c1cd587992)
