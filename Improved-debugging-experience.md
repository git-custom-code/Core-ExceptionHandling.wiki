## Improved debugging experience

In order to make debugging exceptions easier from within visual studio, all exceptions that derive from **_LocalizableException_** provide 3 additional properties: 
* **Context:**  
  The **_ExceptionContext_** type encapsulates the following information, that can help developers to find the 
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
  
  In addition to the above the **_ExceptionContext_** type has an overload for the **_ToString_** method, that will 
  display its data formatted as _TypeName.MethodName (LineNumber)_ within visual studio's watch windows or tooltips (see 
  screenshots below).
* **CausingExceptions**  
  Quiet similar to [GetBaseException](https://docs.microsoft.com/en-us/dotnet/api/system.exception.getbaseexception?view=netcore-2.0#System_Exception_GetBaseException) this property contains the exception's innermost exception that is 
  not null (or null if no such exception exist). 
* **CausingContexts:**  
awdawd



![image](https://user-images.githubusercontent.com/15171480/38167898-18635558-353f-11e8-904f-85e181e74a03.png)