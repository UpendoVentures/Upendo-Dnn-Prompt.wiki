# `debug-mode`  
When used, this command will enable or disable debug mode in DNN, in three different areas. 

- Website configuration file (`web.config`)  
- Log4net configuration file (`DotNetNuke.log4net.config`)  
- Host Settings (security > more > debug mode)  

## Command 

| **Command**  | **Description**                                                                                     |
|--------------|-----------------------------------------------------------------------------------------------------|
| `debug-mode` | This command works like a toggle. Entering it will reverse the prior operation. If in debug, it gets turned off. If already off, it's turned on. |

## Arguments  
This prompt does not have any flags at this time. 

## Output  
If successful, you'll see a message like below in the Prompt window.  

When turning OFF debug mode:  
```  
Debugging has been turned off in all areas of the site.  
```  

When turning ON debug mode:  
```  
Debugging has been enabled throughout the site. All visitors will experience slow page loads for the next few moments.  
```  

If an error occurs, it should be displayed to you in the Prompt window.  If not, you'll find it in the Log4net log files. 