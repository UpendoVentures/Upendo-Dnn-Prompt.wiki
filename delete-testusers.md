# `delete-testusers`  
This command will delete the demo users created by the [set-testusers](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/wiki/set-testusers) command. If the user account(s) are not found, it just keeps going and ignores the missing user account.

When deleting the test user accounts, it attempts to find the user accounts by username. These usernames are hard-coded in the [set-testusers](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/wiki/set-testusers) command, as this is not meant to be used in production. So, there is little to no chance to impact an actual end-user. If you're going to use this command in production, you should first test in a staging instance to see if the user names exist or not.

## Added In Version  

- [Upendo DNN Prompt v1.7.0](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/releases/tag/01.07.00)  

## Command 

| **Command**  | **Description**                                                                                     |
|--------------|-----------------------------------------------------------------------------------------------------|
| `delete-testusers` | Attempts to delete all of the test users created by the `set-testusers` command. |

## Arguments  
This prompt does not have any flags at this time.

## Output  
If successful, you should see a message for each test user, stating the result of the creation of the account.  

User Deleted:  
```bash  
Successfully deleted test user accounts... We saved some time together. Yay!  :)
```  

## Additional Notes   
This command has a companion command, [`set-testusers`](https://github.com/UpendoVentures/Upendo-Dnn-Prompt/wiki/set-testusers).  The `set-testusers` command will create the users to be deleted by the `delete-testusers` command, here.  

### Screenshots  

**Users Deleted**  
![upendoventures-prompt-deletetestusers-success](https://github.com/user-attachments/assets/cc5d70c6-bdac-49a7-a72c-859f4e19f511)
