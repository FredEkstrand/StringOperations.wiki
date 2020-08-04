# StringOperations.Remove Method (String, Char[])
 

Returns a new string in which the specified characters from the current string are deleted.

**Namespace:**&nbsp;<a href="N_Ekstrand_Text">Ekstrand.Text</a><br />**Assembly:**&nbsp;StringOperations (in StringOperations.dll) Version: 1.0.0.3 (1.0.0.3)

## Syntax

**C#**<br />
``` C#
public static string Remove(
	this string str,
	char[] oldChars
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Remove ( 
	str As String,
	oldChars As Char()
) As String
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static String^ Remove(
	String^ str, 
	array<wchar_t>^ oldChars
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Remove : 
        str : string * 
        oldChars : char[] -> string 

```


#### Parameters
&nbsp;<dl><dt>str</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />String to have characters deleted.</dd><dt>oldChars</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a>[]<br />Character array of characters to be deleted from the given string.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Returns a new string which the specified characters are deleted.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Ekstrand_Text_StringOperations">StringOperations Class</a><br /><a href="Overload_Ekstrand_Text_StringOperations_Remove">Remove Overload</a><br /><a href="N_Ekstrand_Text">Ekstrand.Text Namespace</a><br />