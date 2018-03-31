## Improve debugging experience

In order to make debugging exceptions easier from within visual studio, all exceptions that derive from **_LocalizableException_** provide 3 additional properties: 
* **Context:**  
  The **_ExceptionContext_** encapsulates the following information, that hopefully will help developers to find the 
  location where the exception was thrown more easily and faster:
  * **TypeName:**  
    The name of the type that has thrown the exception
  * **MethodName:**  
    The name of the method that has thrown the exception
  * **FileName:**  
    The file name and absolute path of the source code file that has thrown the exception (if pdb's are deployed, 
    otherwise null)
  * **LineNumber:**  
    The line number inside of the source code file where the exception was thrown (if pdb's are deployed, 
    otherwise null)
  
  The **_ExceptionContext_**
* **CausingContexts:**  
awdawd
* **CausingExceptions**


![image](https://user-images.githubusercontent.com/15171480/38167898-18635558-353f-11e8-904f-85e181e74a03.png)