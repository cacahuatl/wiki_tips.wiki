# Debugging/Logging
To have a better result from exception you could use **CallerArgumentExpression**.
It will provide a name of parameter, if you for example have a generic method and you want to know what is passed when it brokes you can just used:
```c#
public static void SomeNameOfMethod<T>(IEnumarable<T> value, [CallerArgumentExpression("value")] string message = "")
{
   throw new ArgumentException("something goes wrong!", message);
}
```
_note that string parameter in CallerArgumentExpression must be the same as the parameter of method._

#  Syntax Helpers
***
```c#
var someValue = "xyz";
var neededString = $"/document/{someValue}";
```

***
```c#
public string GiveMeSomething(string x, string y)
     => x+y;
```

***
```c#
condition ? true : false
```
