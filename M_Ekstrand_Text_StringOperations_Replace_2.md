# StringOperations.Replace Method (String, String[], String)
 

Returns a new string in which all occurrences of all substring in an array with the specified Unicode character.

**Namespace:**&nbsp;<a href="N_Ekstrand_Text">Ekstrand.Text</a><br />**Assembly:**&nbsp;StringOperations (in StringOperations.dll) Version: 1.0.0.3 (1.0.0.3)

## Syntax

**C#**<br />
``` C#
public static string Replace(
	this string str,
	string[] stra,
	string strn
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function Replace ( 
	str As String,
	stra As String(),
	strn As String
) As String
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static String^ Replace(
	String^ str, 
	array<String^>^ stra, 
	String^ strn
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member Replace : 
        str : string * 
        stra : string[] * 
        strn : string -> string 

```


#### Parameters
&nbsp;<dl><dt>str</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />String to have its substring replaced.</dd><dt>stra</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />String array of substring to be replaced.</dd><dt>strn</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />String to replace all occurrences found.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Returns a new string with all occurrences of defined substrings replaced.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Ekstrand_Text_StringOperations">StringOperations Class</a><br /><a href="Overload_Ekstrand_Text_StringOperations_Replace">Replace Overload</a><br /><a href="N_Ekstrand_Text">Ekstrand.Text Namespace</a><br />