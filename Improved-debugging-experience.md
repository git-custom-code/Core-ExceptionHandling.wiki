## For exceptions derived from LocalizableException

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
  not null (or null if no such exception exist). Compared to the .NET framework implementation the **_CausingExceptions_** 
  property is implemented as **_ReadonlyCollection_** in order to support [AggregateException](https://docs.microsoft.com/en-us/dotnet/api/system.aggregateexception?view=netcore-2.0#System_Exception_GetBaseException)s: When two or more awaited tasks have thrown an exception, the collection contains 
  the innermost exception of each task.  
  For improved readability the **_ReadonlyCollection_**'s **_ToString_** overload will display the first element inside of 
  visual studio's watch windows, if the collection contains only one element (see screenshots below).
* **CausingContexts:**  
  This is a collection of **_ExceptionContext_**s for each **_CausingException_**.

![image](https://user-images.githubusercontent.com/15171480/38167898-18635558-353f-11e8-904f-85e181e74a03.png)

![image](https://user-images.githubusercontent.com/15171480/38206194-c7b32e3c-36a9-11e8-96ce-41b911c77346.png)

## For other exceptions

All other exceptions can use one of the following extension methods to obtain the same information at runtime: **_GetContext_**, **_GetCausingExceptions_** and **_GetCausingContexts_** (note that the above mentioned **_LocalizableException_** properties use those extension methods internally).