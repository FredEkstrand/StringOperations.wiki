# StringOperations.FirstCharToLowercase Method 
 

Returns a new string in which the first character in the string is set to lower case.

**Namespace:**&nbsp;<a href="N_Ekstrand_Text">Ekstrand.Text</a><br />**Assembly:**&nbsp;StringOperations (in StringOperations.dll) Version: 1.0.0.3 (1.0.0.3)

## Syntax

**C#**<br />
``` C#
public static string FirstCharToLowercase(
	this string str
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function FirstCharToLowercase ( 
	str As String
) As String
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static String^ FirstCharToLowercase(
	String^ str
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member FirstCharToLowercase : 
        str : string -> string 

```


#### Parameters
&nbsp;<dl><dt>str</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />String to have its first character set to lower case.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A string that is equivalent to this instance except that the first character is lower case.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Ekstrand_Text_StringOperations">StringOperations Class</a><br /><a href="N_Ekstrand_Text">Ekstrand.Text Namespace</a><br />