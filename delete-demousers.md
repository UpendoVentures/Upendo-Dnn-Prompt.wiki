# `delete-demousers`  
This command will delete the demo users created by the [`set-demousers`](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/wiki/set-demousers) command.  If the user account(s) are not found, it just keeps going and ignores the missing user account.  

When deleting the demo user accounts, it attempts to find the user accounts by username.  These usernames are hard-coded in the [`set-demousers`](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/wiki/set-demousers) command, as this is not meant to be used in production.  So, there is little to no chance to impact an actual end-user.  If you're going to use this command in production, you should first test in a staging instance to see if the user names exist or not.  

## Added In Version  

- [Upendo DNN Prompt v1.6.0](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/releases/tag/01.06.00)  

## Command 

| **Command**  | **Description**                                                                                     |
|--------------|-----------------------------------------------------------------------------------------------------|
| `delete-demousers` | Attempts to delete the user accounts created by the `set-demousers` command. |

## Arguments  
This prompt does not have any flags at this time. 

## Output  
If successful, you should see a message for each demo user deleted, stating the result of the deletion of the account.  

User Deleted:  
```bash  
Successfully deleted user account: Jane Doe (jdoe@example.com).  
```  

User Doesn't Exist:    
```bash  
User account does not exist, not deleted: Jane Doe (jdoe@example.com).  
```  

Error Creating User:  
```bash  
Error creating user: Jane Doe (jdoe@example.com).  
```  
(__if this happens, check the Admin Log to see why, or run `[set-debug](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/wiki/set-debug)` and then check the Log4NET log file for more details.__)  

## Additional Notes   

This command has a companion command, [`set-demousers`](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/wiki/set-demousers).  The [`set-demousers`](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/wiki/set-demousers) command will create the user accounts this `delete-demousers` command is attempting to delete.  

### Screenshots  

**Users Exist on Delete**  
![image](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/assets/938023/739af9f7-c96e-4556-b99c-916184cf8a5f)


**Users Don't Exist on Delete**  
![image](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/assets/938023/102ae204-5019-4bcc-bbf1-7002ad0fbf7b)
