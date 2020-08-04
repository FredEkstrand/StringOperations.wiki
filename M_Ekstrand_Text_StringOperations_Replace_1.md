# StringOperations.Replace Method (String, Char[], Char[])
 

Returns a new string in which all occurrences of all Unicode characters in an array are replaced with the specified Unicode characters in an array at the same element index.

**Namespace:**&nbsp;<a href="N_Ekstrand_Text">Ekstrand.Text</a><br />**Assembly:**&nbsp;StringOperations (in StringOperations.dll) Version: 1.0.0.3 (1.0.0.3)

## Syntax

**C#**<br />
``` C#
public static string Replace(
	this string str,
	char[] oldChars,
	char[] newChars
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Replace ( 
	str As String,
	oldChars As Char(),
	newChars As Char()
) As String
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static String^ Replace(
	String^ str, 
	array<wchar_t>^ oldChars, 
	array<wchar_t>^ newChars
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Replace : 
        str : string * 
        oldChars : char[] * 
        newChars : char[] -> string 

```


#### Parameters
&nbsp;<dl><dt>str</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />String to have its characters replaced.</dd><dt>oldChars</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a>[]<br />Character array of characters to be replaced</dd><dt>newChars</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a>[]<br />Character array to replace all occurrences of defined characters in the character array index by index.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Returns a new string with all characters occurrences replaced by index in replacement character array.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Ekstrand_Text_StringOperations">StringOperations Class</a><br /><a href="Overload_Ekstrand_Text_StringOperations_Replace">Replace Overload</a><br /><a href="N_Ekstrand_Text">Ekstrand.Text Namespace</a><br />