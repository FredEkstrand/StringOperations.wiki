# StringOperations.EscapeIllegalChars Method 
 

Remove all escape and illegal characters in a file name

**Namespace:**&nbsp;<a href="N_Ekstrand_Text">Ekstrand.Text</a><br />**Assembly:**&nbsp;StringOperations (in StringOperations.dll) Version: 1.0.0.3 (1.0.0.3)

## Syntax

**C#**<br />
``` C#
public static string EscapeIllegalChars(
	this string str
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function EscapeIllegalChars ( 
	str As String
) As String
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static String^ EscapeIllegalChars(
	String^ str
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member EscapeIllegalChars : 
        str : string -> string 

```


#### Parameters
&nbsp;<dl><dt>str</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />String to have illegal characters removed if present.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Returns a new string with each illegal character(s) removed.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Ekstrand_Text_StringOperations">StringOperations Class</a><br /><a href="N_Ekstrand_Text">Ekstrand.Text Namespace</a><br />