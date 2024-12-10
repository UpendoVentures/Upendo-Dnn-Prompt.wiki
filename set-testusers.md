# `set-testusers`  
When working on building a website or extension, you often need some test users to use for your work. This command adds a handful of test user accounts for you. You can add the `--howmany` parameter to define how many users you want to create. Otherwise, `100` will be created by default.  

This is not meant to be used in production, necessarily.  Instead, the intent is for this command to be used to help you prepare demos and test environments more easily.  This could be for sales presentations, conference/user group demos, internal demos, etc.  It's really up to you.  

## Added In Version  

- [Upendo DNN Prompt v1.7.0](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/releases/tag/01.07.00)  

## Command 

| **Command**  | **Description**                                                                                     |
|--------------|-----------------------------------------------------------------------------------------------------|
| `set-testusers` | When working on building a website or extension, you often need some test users to use for your work. This command adds a handful of test user accounts for you. You can add the `--howmany` parameter to define how many users you want to create. Otherwise, `100` will be created by default. |

## Arguments  
The flags below can help you determine exactly how to use this prompt.  

| **Flag**  | **Type** | **Default** | **Description**                                                                                                                      |
|-----------|----------|-------------|--------------------------------------------------------------------------------------------------------------------------------------|
| `--howmany`  | Integer   | (100)     | Enter the number of user accounts you want to create. |

## Output  
If successful, you should see a message for each test user, stating the result of the creation of the account.  

User Created:  
```bash  
Successfully created user: testuser-1 ({testuser-1@example.com}).  
```  

User Exists:  
```bash  
User already exists, not created: testuser-1 ({testuser-1@example.com}).  
```  

Error Creating User:  
```bash  
Error creating user: testuser-1 ({testuser-1@example.com}).  
```  
(__if this happens, check the Admin Log to see why, or run [`set-debug`](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/wiki/set-debug) and then check the Log4NET log file for more details.__)  

## Additional Notes   
The password for each user account is the same.  See the command notes above.  

This command has a companion command, [`delete-testusers`](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/wiki/delete-testusers).  The `delete-testusers` command will remove the users created by the `set-testusers` command, here.  

### Screenshots  

**Users Created and Deleted**  
![upendoventures-prompt-settestusers-success](https://github.com/user-attachments/assets/91d03c26-8f13-45e5-9b21-f10f4d3b09c3)

![upendoventures-prompt-settestusers-success-howmany](https://github.com/user-attachments/assets/4208c933-d483-4708-bdc5-40c9e2cbe3fc)

![upendoventures-prompt-deletetestusers-success](https://github.com/user-attachments/assets/cc5d70c6-bdac-49a7-a72c-859f4e19f511)

**Flag Error**  
![upendoventures-prompt-settestusers-failure](https://github.com/user-attachments/assets/e6ac37af-b4f0-4026-8880-df678d6cba75)



