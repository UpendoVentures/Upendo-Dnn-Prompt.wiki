# `set-demousers`  
This command helps you add a handful of test user accounts to be used on your DNN website.  These user accounts are generic user accounts, using popular (geeky) characters from various movies in recent years.  

This is not meant to be used in production, necessarily.  Instead, the intent is for this command to be used to help you prepare demos and test environments more easily.  This could be for sales presentations, conference/user group demos, internal demos, etc.  It's really up to you.  

## Added In Version  

- [Upendo DNN Prompt v1.6.0](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/releases/tag/01.06.00)  

## Command 

| **Command**  | **Description**                                                                                     |
|--------------|-----------------------------------------------------------------------------------------------------|
| `set-demousers` | Adds a handful of user accounts that can be used for testing. The password for each user account is `Dnn2002!`. |

## Arguments  
This prompt does not have any flags at this time. 

## Output  
If successful, you should see a message for each demo user, stating the result of the creation of the account.  

User Created:  
```bash  
Successfully created user: Jane Doe (jdoe@example.com).
```  

User Exists:  
```bash  
User already exists, not created: Jane Doe (jdoe@example.com).  
```  

Error Creating User:  
```bash  
Error creating user: Jane Doe (jdoe@example.com).  
```  
(__if this happens, check the Admin Log to see why, or run [`set-debug`](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/wiki/set-debug) and then check the Log4NET log file for more details.__)  

## Additional Notes   
The password for each user account is the same.  See the command notes above.  

This command has a companion command, [`delete-demousers`](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/wiki/delete-demousers).  The `delete-demousers` command will remove the users created by the `set-demousers` command, here.  

### Screenshots  

**Users Created and Deleted**  
![image](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/assets/938023/62b2cab3-587f-4781-8b9f-c0696a6cff74)

**Users Already Exist on Create**  
![image](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/assets/938023/164fe89f-c8de-4d79-bfac-b0d77cf094e2)

**Users Don't Exist on Delete**  
![image](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/assets/938023/0c642e8a-5db6-43d3-bf21-885b5bdc714a)
