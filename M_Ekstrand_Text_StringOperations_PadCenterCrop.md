# StringOperations.PadCenterCrop Method 
 

Center align text in a defined string column. If given string is larger it would be centered and crop on both ends.

**Namespace:**&nbsp;<a href="N_Ekstrand_Text">Ekstrand.Text</a><br />**Assembly:**&nbsp;StringOperations (in StringOperations.dll) Version: 1.0.0.3 (1.0.0.3)

## Syntax

**C#**<br />
``` C#
public static string PadCenterCrop(
	this string str,
	int totalWidth,
	char paddingChar = ''
)
```

**VB**<br />
``` VB
<ExtensionAttribute>
Public Shared Function PadCenterCrop ( 
	str As String,
	totalWidth As Integer,
	Optional paddingChar As Char = ""C
) As String
```

**C++**<br />
``` C++
public:
[ExtensionAttribute]
static String^ PadCenterCrop(
	String^ str, 
	int totalWidth, 
	wchar_t paddingChar = L''
)
```

**F#**<br />
``` F#
[<ExtensionAttribute>]
static member PadCenterCrop : 
        str : string * 
        totalWidth : int * 
        ?paddingChar : char 
(* Defaults:
        let _paddingChar = defaultArg paddingChar ''
*)
-> string 

```


#### Parameters
&nbsp;<dl><dt>str</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />String to be inserted in the string column</dd><dt>totalWidth</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Integer string column width (length).</dd><dt>paddingChar (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/k493b04s" target="_blank">System.Char</a><br />Char char value used to padded the inserted string into defined string column.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Return a string with the inserted string centered aligned. The return string would also cropped any characters from the given string if needed.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Ekstrand_Text_StringOperations">StringOperations Class</a><br /><a href="N_Ekstrand_Text">Ekstrand.Text Namespace</a><br />